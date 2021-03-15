OSPF Is an oddity, requiring a lot of manual work to perform. OSPF is mainly to bridge the gaps between networks, allowing a packet to successfully move from one network to the other across multiple others without getting lost. This works on small scale networks, but larger scale networks will need a more automated solution (Probably discover in class later)

---OSPF CONFIGURATION---
Once all the devices are connected and have been given their IP per ports, the process of enabling OSPF is rather simple

First, navigate to a router's config tab

router#(config)> router OSPF (instance number, 1 is a decent default)

Example:

router#(config)> router OSPF 1

This will then move the user over to an OSPF interface. Configuration here is important, and attention to detail must be made. A misconfiguration anywhere in the network can render OSPF useless. Wildcard Masks are used here, and they are pretty much the opposite of a subnet. To find the Wildcard Mask simply insert the bits missing from the subnet.

router#(config-router) network (network address) (wildcard mask) area 0

Example: (Config for a port, 10.1.20.1/30

router#(config-router) network 10.1.20.0 0.0.0.3 area 0

Repeat this process for every router port used, and ensure that the information used is according to plan. In the event that an OSPF configuration is incorrect, you may have to clear the whole OSPF config from the router. The command for the whole clear is at the base level:

router# clear ip ospf neighbor

At the end, fast forward a couple minutes as OSPF can take a bit to properly configure. Then, simulate a ping across the network to see if there are any hang ups. The first ping may fail, but others should work afterwards. If a whole default ping fails attempt to track where the packet gets lost and investigate that nodes OSPF configuration. 

Everything should work after this, thankfully OSPF is low maintenance after the configuration. 

