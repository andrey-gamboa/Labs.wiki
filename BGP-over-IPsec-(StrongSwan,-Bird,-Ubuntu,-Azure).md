## Site to Site VPN between Ubuntu VM [running StrongSwan(Ipsec) and Bird (BGP)] and Microsoft Azure

### Topology
VM A and VM B should be able to comunicate to each other through the VPN between the Virtual Network Gateway and the Ubuntu Server.
![S2S_with_BGP_Ubuntu-Azure](https://github.com/tagleiva/AzLabs/blob/main/S2S_with_BGP_Ubuntu-Azure.PNG)

### Workflow
***Create VMA, VMB and Ubuntu Server Virtual Machines, VNETs and Subnets needed for the Topology.
1. OS: Ubuntu 18.04
2. Size: Nt defined, I am using Standard DS1 v2

****Create the Virtual Network Gateway, Local Network Gateway and Connection.  
1. In the VNG BGP we will configure a "Custom Azure APIPA BGP IP Address" in this lab I will use 169.254.21.0/30 (Azure VNG: 169.254.21.2 and Ubuntu 169.254.21.1), Azure ASN 65515, Remote IP as the Ubuntu Server's Public IP.
2. In the LNG we will configure as remote BGP IP 169.254.21.1, as adress spaces the Ubuntu Server's NIC IP 10.6.0.4/32, Remote ASN I am using 64512.

**** Lets work on the Ubuntu Server configuration.
1. update

`fffffeeee`




