For our scenario, we were required to have 2 sites. 

One site is the local site for our users consisting of 3 separate VLANs, and the other where the DNS server and File share would be located. 

![alt text](https://github.com/NetworkProtectVeteran/Network/blob/main/topology.png)

The diagram depicts the two sites. On one side we have the remote DNS server and a potential file share server connected to a switch with the internal IP designation of 192.168.10.0/24 and VLAN 10 allowing for expansion of this VLAN if needed. 

The two routers will also be part of the VPN tunnel we use to secure the communication between both sites. 

On the remote client site, we have the router connected to a switch that connects the 3 client to a representation of the 3 VLANs

VLAN 20 - 192.168.20.0/24 - Sales & Marketing 
VLAN 30 - 192.168.30.0/24 - R&D 
VLAN 40 - 192.168.40.0/24 - Future Expansion 
