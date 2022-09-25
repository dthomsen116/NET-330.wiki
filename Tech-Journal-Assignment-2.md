# Lab 3-3: DHCP Server in Packet Tracer


## Common Responses

This lab focused on configuring a DHCP Server in Packet Tracer to assign IP's to laptops and workstations.

## Notes
* 

* 

* 

* 


## ## Process

* Using The Subneting table from last week, Configure the DHCP Server

> * asdfasdf


**USEFUL COMMANDS WHILE DOING THIS**


* (config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)


* (config-if-range)switchport access vlan x (defines the vlan for all ports in the range)

* Next was to config end devices (Laptops, PCs, Lab PCs)

* In settings, set the proper IP, Gateway, and Subnet According to the aforementioned chart. 

* Next, Config Trunk Ports on the Core Switches so they can communicate.

* Then enable routing on the core switches.

**USEFUL COMMANDS WHILE DOING THIS**

* (config)ip routing (turns on routing on multilayer switches)

* (config)interface vlan 100 (brings you into vlan interface config mode)

* (config-if)ip address 10.116.100.1 255.255.255.0 (set the ip address of 10.116.100.1 for vlan 100 on a routing switch)
      
      * NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan






## Additional Tech Journal Notes

### Commands to navigate different modes:

* (Router>) - User Exec mode
* (Router#) - "_enable_" - privileged EXEC mode
* (Router(config)#) - "_config_" - Configuration Mode
* Router(config-if)# - "_interface_" - Interface Configuration 
