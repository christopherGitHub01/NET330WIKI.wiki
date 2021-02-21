To configure DNS, a similar approach will be needed as DHCP. 

First, assign an IP to the DNS server, as you did the DHCP (Network needs an address for the device that translates names into IP)

After that, make sure your on the right port/vlan before proceeding, 1 in this case but for other networks just ensure its in the 'admin' level.

to create an A record, navigate to services and DNS, then input the name of the server along with it's IP address. With this simple part done, your halfway through.

To fully finalize the process, you'll also need to update DHCP see that automatically assigned devices have a DNS address to talk to. Open up the DHCP server again and go into the pools. Manually edit each vlan pool's DNS address to match that of the DNS server you configured before. Save each change, and confirm all pools are pointing towards the DNS before exiting. 

After that, you will need to update all the workstations as they are currently configured with an 'old' version, and thus no dns service. To force an update you can do a slew of things, but honestly the easiest is to shut off dhcp and turn it back on. This does the trick and suddenly now everything can use DNS to resolve names to IP's. 

This lab had an odd bug where I couldn't use 1 in the third octet, requiring me to pump everything up by 1 in order to use /23. Peculiar but easy to get around. Other then that no major issues. Just ensure the trunk ports are properly configured, especially for the DNS server so it can get requests from all vlans.  