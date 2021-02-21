To create pools, drag out a 'server' item onto the file map and click onto it, going to Services and DHCP.

to create a pool, just fill out the information in that box prompt. Minimum information you need is the gateway (start of the address), the start address(the IP's that can be given from that pool), the subnet(how large the pool is as well as other things),and the max amount of users. The total the subnet gives will be subtracted from how many you cut out from the start IP, for example if you start with the last octet at 20 and have a /24 subnet, you will only have 236 users instead of the 254 you expect, as the machine takes some away.  

If done correctly, directly connected a workstation to the Core with DHCP on will allow designation. It won't go further through the network without assistance though. To allow DHCP into the edge switches, you will need to designate an 'IP helper-address' to the DHCP server. Think of it like direct directions on a map to a building. 

To install the helper, go to each vlan you want traffic through and use IP helper, Skeleton below:

enable
config t
int vlan (number)
ip helper-address (ip of server)

example:

enable
config t
int vlan 100
ip helper-address 10.17.1.1

With this done for each edge switch, you can enable DHCP on the other workstation to get an IP address automatically from the pools. 

In the event this doesn't work, make sure your vlans have IP assigned to them. If your vlans don't have IP's, they don't know which pool to pull from. 
