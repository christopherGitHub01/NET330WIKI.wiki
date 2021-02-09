Christopher Wargo

Commands for Cisco:
Enable: enables the basic functions of the router, will know your in this mode by seeing the '#' in the command prompt

Config Terminal (config t): Enables configuration commands on the router, such as assigning IP's or VLAN's
will know your in this mode by seeing (config) in the command prompt

exit: will back you out one step in the device ladder, for example 'exiting' out of (config) will spit you out to '#', and exiting from there will leave you at a base router interface. Another exit from there will simple exit you out of the CLI until you turn it back on. 

Creating VLANS: 
(command process)

router>enable
router#vlan database
router(vlan)vlan (vlan number) name (vlan name)

(Command COMPLETE)

Assigning VLAN ports
(command process)

router>enable
router#config t
router(config)interface range (port name) (numbers, can use "number  - number" to assign vlan to multiple at once)
router(config-if-range)switchport (mode, access or trunk) vlan (vlan number)

(Command COMPLETE)

