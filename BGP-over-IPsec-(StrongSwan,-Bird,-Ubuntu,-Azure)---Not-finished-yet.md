## Site to Site VPN between Ubuntu VM [running StrongSwan(Ipsec) and Bird (BGP)] and Microsoft Azure

### Topology
VM A and VM B should be able to comunicate to each other through the VPN between the Virtual Network Gateway and the Ubuntu Server.
![S2S_with_BGP_Ubuntu-Azure](https://github.com/tagleiva/AzLabs/blob/main/S2S_with_BGP_Ubuntu-Azure.PNG)

### Workflow
**Create VMA, VMB and Ubuntu Server Virtual Machines, VNETs and Subnets needed for the Topology.**
1. OS: Ubuntu 18.04
2. Size: Nt defined, I am using Standard DS1 v2

**Create the Virtual Network Gateway, Local Network Gateway and Connection.**  
1. In the VNG BGP we will configure a "Custom Azure APIPA BGP IP Address" in this lab I will use 169.254.21.0/30 (Azure VNG: 169.254.21.2 and Ubuntu 169.254.21.1), Azure ASN 65515, Remote IP as the Ubuntu Server's Public IP.
2. In the LNG we will configure as remote BGP IP 169.254.21.1, as adress spaces the Ubuntu Server's NIC IP 10.6.0.4/32, Remote ASN I am using 64512.

**Lets work on the Ubuntu Server configuration.**

1. Update Ubuntu `sudo apt update`
2. Install StrongSwan `sudo apt install strongswan strongswan-pki`
3. Enable IP forwarding, in file /etc/sysctl.d/99-forwarding.conf  add or uncomment the line `net.ipv4.ip_forward = 1`
4. Configure BIRD, in file /etc/bird/bird.conf

		#Config example for bird 1.6;

		#debug protocols all;
		
		router id 169.254.21.1;
		
		# Watch interface up/down events
		protocol device {
		       scan time 10;
		}
		
		# Import interface routes (Connected)
		# (Not required in this example as kernel import all is used here to workaround the /32 on eth0 GCE VM setup)
		#protocol direct {
		#       interface "*";
		#}
		
		# Sync routes to kernel
		protocol kernel {
		       learn;
		       merge paths on; # For ECMP
		       export filter { 
		              krt_prefsrc = 10.6.0.4; # Internal IP Address of the strongSwan VM. 
		              accept; # Sync all routes to kernel
		       };
		       import all; # Required due to /32 on GCE VMs for the static route below
		}
		
		# Configure a static route to make sure route exists
		protocol static {
		       # Network connected to eth0
		       route 10.6.0.0/24 recursive 10.6.0.1; # Network connected to eth0
		       # Or blackhole the aggregate
		       # route 10.164.0.0/20 blackhole; 
		}
		
		# Prefix lists for routing security
		# (Accept /24 as the most specific route)
		define GCP_VPC_A_PREFIXES = [ 10.5.0.0/16{16,24} ]; # VPC A address space
		define LOCAL_PREFIXES     = [ 10.6.0.0/16{16,24} ];  # Local address space
		
		# Filter received prefixes
		filter gcp_vpc_a_in
		{
		      if (net ~ GCP_VPC_A_PREFIXES) then accept;
		      else reject;
		}
		
		# Filter advertised prefixes
		filter gcp_vpc_a_out
		{
		      if (net ~ LOCAL_PREFIXES) then accept;
		      else reject;
		}
		
		template bgp gcp_vpc_a {
		       keepalive time 20;
		       hold time 60;
		       graceful restart aware; # Cloud Router uses GR during maintenance
		       #multihop 3; # Required for Dedicated/Partner Interconnect
		
		       import filter gcp_vpc_a_in;
		       import limit 10 action warn; # restart | block | disable
		
		       export filter gcp_vpc_a_out;
		       export limit 10 action warn; # restart | block | disable
		}
		
		protocol bgp gcp_vpc_a_tun1 from gcp_vpc_a
		{
		       local 169.254.21.1 as 64512;
		       neighbor 169.254.21.2 as 65515;
		}
5. Disable automatic routes in strongSwan, add in /etc/strongswan.d/vti.conf

		charon {
			# We will handle routes by ourselves
			install_routes = no
		}
6. Create a script that will configure the VTI interface. This script is called every time a new tunnel is established, and it takes care of proper interface configuration, including MTU, etc. Create file /var/lib/strongswan/ipsec-vti.sh

		#!/bin/bash
		set -o nounset
		set -o errexit

		IP=$(which ip)

		PLUTO_MARK_OUT_ARR=(${PLUTO_MARK_OUT//// })
		PLUTO_MARK_IN_ARR=(${PLUTO_MARK_IN//// })

		VTI_TUNNEL_ID=${1}
		VTI_REMOTE=${2}
		VTI_LOCAL=${3}

		LOCAL_IF="${PLUTO_INTERFACE}"
		VTI_IF="vti${VTI_TUNNEL_ID}"
		# GCP's MTU is 1460, so it's hardcoded
		GCP_MTU="1460"
		# ipsec overhead is 73 bytes, we need to compute new mtu.
		VTI_MTU=$((GCP_MTU-73))

		case "${PLUTO_VERB}" in
			up-client)
				${IP} link add ${VTI_IF} type vti local ${PLUTO_ME} remote ${PLUTO_PEER} okey ${PLUTO_MARK_OUT_ARR[0]} ikey ${PLUTO_MARK_IN_ARR[0]}
				${IP} addr add ${VTI_LOCAL} remote ${VTI_REMOTE} dev "${VTI_IF}"
				${IP} link set ${VTI_IF} up mtu ${VTI_MTU}

				# Disable IPSEC Policy
				sysctl -w net.ipv4.conf.${VTI_IF}.disable_policy=1

				# Enable loosy source validation, if possible. Otherwise disable validation.
				sysctl -w net.ipv4.conf.${VTI_IF}.rp_filter=2 || sysctl -w net.ipv4.conf.${VTI_IF}.rp_filter=0

				# If you would like to use VTI for policy-based you shoud take care of routing by yourselv, e.x.
				#if [[ "${PLUTO_PEER_CLIENT}" != "0.0.0.0/0" ]]; then
				#    ${IP} r add "${PLUTO_PEER_CLIENT}" dev "${VTI_IF}"
				#fi
				;;
			down-client)
				${IP} tunnel del "${VTI_IF}"
				;;
		esac

		# Enable IPv4 forwarding
		sysctl -w net.ipv4.ip_forward=1

		# Disable IPSEC Encryption on local net
		sysctl -w net.ipv4.conf.${LOCAL_IF}.disable_xfrm=1
		sysctl -w net.ipv4.conf.${LOCAL_IF}.disable_policy=1
7. Make /var/lib/strongswan/ipsec-vti.sh executable using `chmod +x /var/lib/strongswan/ipsec-vti.sh`

8. Configure IPSEC preshared key in /var/lib/strongswan/ipsec.secrets add a line `20.62.248.53 : PSK "Andrey"`

9. Configure the Ipsec Connection in file /var/lib/strongswan/ipsec.conf

		config setup
		conn %default
			keylife=3600s
			ikelifetime=28800s
			type=tunnel
			keyexchange=ikev2
			reauth=no
			ike=aes256-sha256-modp1024!
			esp=aes256-sha256-modp1024!
			authby=psk

		conn net-net
			leftupdown="/var/lib/strongswan/ipsec-vti.sh 0 169.254.21.2/30 169.254.21.1/30"
			left=10.6.0.4 # In case of NAT set to internal IP, e.x. 10.164.0.6 Local
			leftid=10.6.0.4
			leftsubnet=0.0.0.0/0
			leftauth=psk
			right=168.62.160.75 # Azure side
			rightid=168.62.160.75
			rightsubnet=0.0.0.0/0
			# auto=add - means strongSwan won't try to initiate it
			# auto=start - means strongSwan will try to establish connection as well
			# Note that Azure will also try to initiate the connection
			auto=start
			# dpdaction=restart - means strongSwan will try to reconnect if Dead Peer Detection spots
			#                  a problem. Change to 'clear' if needed
			dpdaction=restart
			# mark=%unique - We use this to mark VPN-related packets with iptables
			#                %unique ensures that all tunnels will have a unique mark here
			mark=%unique

10. Start strongSwan and BIRD

		systemctl start bird
		systemctl start strongswan

### Validation

Is not needed to run all commands adding as much as possible here for reference.

1. Check if strongSwan and BRID are running, `systemctl status bird` and/or  `systemctl enable  strongswan`. Both should be running.

		root@Ubuntu16:/home/angamboa# systemctl status bird
		● bird.service - BIRD Internet Routing Daemon (IPv4)
		   Loaded: loaded (/lib/systemd/system/bird.service; enabled; vendor preset: enabled)
		   Active: active (running) since Tue 2021-09-14 02:22:39 UTC; 2h 36min ago
		  Process: 17052 ExecStartPre=/usr/sbin/bird -p (code=exited, status=0/SUCCESS)
		  Process: 17035 ExecStartPre=/usr/lib/bird/prepare-environment (code=exited, status=0/SUCCESS)
		 Main PID: 17053 (bird)
			Tasks: 1 (limit: 4074)
		   CGroup: /system.slice/bird.service
				   └─17053 /usr/sbin/bird -f -u bird -g bird

		Sep 14 04:49:39 Ubuntu16 bird[17053]: Netlink: File exists


2.  `ipsec up net-net` will try to take up the tunnel or show you the last status. Note that "net-net"  is the connection name previously configured.

		root@Ubuntu16:/home/angamboa# ipsec up net-net
		establishing CHILD_SA net-net{10}
		generating CREATE_CHILD_SA request 330 [ SA No KE TSi TSr ]
		sending packet: from 10.6.0.4[4500] to 168.62.160.75[4500] (352 bytes)
		received packet: from 168.62.160.75[4500] to 10.6.0.4[4500] (368 bytes)
		parsed CREATE_CHILD_SA response 330 [ SA No TSi TSr KE ]
		CHILD_SA net-net{10} established with SPIs cf0cd097_i 3bcdd044_o and TS 0.0.0.0/0 === 0.0.0.0/0
		updown: RTNETLINK answers: File exists
		connection 'net-net' established successfully
		root@Ubuntu16:/home/angamboa#

3. `ipsec statusall` will also show you the status of the connection.

		root@Ubuntu16:/home/angamboa# ipsec statusall
		Status of IKE charon daemon (strongSwan 5.6.2, Linux 5.4.0-1055-azure, x86_64):
		  uptime: 2 hours, since Sep 14 02:17:36 2021
		  malloc: sbrk 1622016, mmap 0, used 803568, free 818448
		  worker threads: 11 of 16 idle, 5/0/0/0 working, job queue: 0/0/0/0, scheduled: 6
		  loaded plugins: charon aesni aes rc2 sha2 sha1 md4 md5 mgf1 random nonce x509 revocation constraints pubkey pkcs1 pkcs7 pkcs8 pkcs12 pgp dnskey sshkey pem openssl fips-prf gmp agent xcbc hmac gcm attr kernel-netlink resolve socket-default connmark stroke updown eap-mschapv2 xauth-generic counters
		Listening IP addresses:
		  10.6.0.4
		  169.254.21.1
		Connections:
			 net-net:  10.6.0.4...168.62.160.75  IKEv2, dpddelay=30s
			 net-net:   local:  [10.6.0.4] uses pre-shared key authentication
			 net-net:   remote: [168.62.160.75] uses pre-shared key authentication
			 net-net:   child:  0.0.0.0/0 === 0.0.0.0/0 TUNNEL, dpdaction=restart
		Security Associations (1 up, 0 connecting):
			 net-net[2]: ESTABLISHED 2 hours ago, 10.6.0.4[10.6.0.4]...168.62.160.75[168.62.160.75]
			 net-net[2]: IKEv2 SPIs: b0efb20ed77ca509_i 8923f2ba0ce6b3de_r*, rekeying in 4 hours
			 net-net[2]: IKE proposal: AES_CBC_256/HMAC_SHA2_256_128/PRF_HMAC_SHA2_256/MODP_1024
			 net-net{8}:  INSTALLED, TUNNEL, reqid 2, ESP in UDP SPIs: ccbc7dae_i c849f3dc_o
			 net-net{8}:  AES_CBC_256/HMAC_SHA2_256_128/MODP_1024, 6696 bytes_i, 0 bytes_o, rekeying in 33 seconds
			 net-net{8}:   0.0.0.0/0 === 0.0.0.0/0
			 net-net{9}:  INSTALLED, TUNNEL, reqid 3, ESP in UDP SPIs: c9bd3f35_i d5dd2ea4_o
			 net-net{9}:  AES_CBC_256/HMAC_SHA2_256_128/MODP_1024, 203687 bytes_i, 217690 bytes_o (2705 pkts, 0s ago), rekeying in 3 minutes
			 net-net{9}:   0.0.0.0/0 === 0.0.0.0/0
			 net-net{10}:  INSTALLED, TUNNEL, reqid 4, ESP in UDP SPIs: cf0cd097_i 3bcdd044_o
			 net-net{10}:  AES_CBC_256/HMAC_SHA2_256_128/MODP_1024, 14163 bytes_i, 0 bytes_o, rekeying in 44 minutes
			 net-net{10}:   0.0.0.0/0 === 0.0.0.0/0

4. `ip address` will show you the ip configuration, you shoudl see the vti interface

		root@Ubuntu16:/home/angamboa# ip address
		1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
			link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
			inet 127.0.0.1/8 scope host lo
			   valid_lft forever preferred_lft forever
			inet6 ::1/128 scope host
			   valid_lft forever preferred_lft forever
		2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
			link/ether 00:0d:3a:1c:56:b7 brd ff:ff:ff:ff:ff:ff
			inet 10.6.0.4/24 brd 10.6.0.255 scope global eth0
			   valid_lft forever preferred_lft forever
			inet6 fe80::20d:3aff:fe1c:56b7/64 scope link
			   valid_lft forever preferred_lft forever
		3: enP17094s1: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master eth0 state UP group default qlen 1000
			link/ether 00:0d:3a:1c:56:b7 brd ff:ff:ff:ff:ff:ff
		4: ip_vti0@NONE: <NOARP> mtu 1480 qdisc noop state DOWN group default qlen 1000
			link/ipip 0.0.0.0 brd 0.0.0.0
		7: **vti0@NONE: <POINTOPOINT**,NOARP,UP,LOWER_UP> mtu 1387 qdisc noqueue state UNKNOWN group default qlen 1000
			link/ipip 10.6.0.4 peer 168.62.160.75
			inet 169.254.21.1 peer 169.254.21.2/30 scope global vti0
			   valid_lft forever preferred_lft forever
			inet6 fe80::5efe:a06:4/64 scope link
			   valid_lft forever preferred_lft forever

5. `ip route` Will show you the routing for the VM, you can see if you are already learning routes over the vti

		root@Ubuntu16:/home/angamboa# ip route
		default via 10.6.0.1 dev eth0 proto dhcp src 10.6.0.4 metric 100
		**10.5.0.0/16 via 169.254.21.2 dev vti0 proto bird src 10.6.0.4**
		10.6.0.0/24 dev eth0 proto kernel scope link src 10.6.0.4
		168.63.129.16 via 10.6.0.1 dev eth0 proto dhcp src 10.6.0.4 metric 100
		169.254.21.0/30 dev vti0 proto kernel scope link src 169.254.21.1
		169.254.169.254 via 10.6.0.1 dev eth0 proto dhcp src 10.6.0.4 metric 100


### References
[How to set up a VPN between strongSwan and Cloud VPN](https://cloud.google.com/community/tutorials/using-cloud-vpn-with-strongswan)


