# Lab 2-1: Subnet Design


## Common Responses

This lab focused on Creating, Designing, and Building a Network, with Subnets and VLANS to match the appropriate computer type.

## Notes
* Making the original address was done with 10.x.0.0/16 where x is the number of the day you were born.


* Using this address, we had to fill out the table used for subnetting the VLANS in the Lab. 


 ![image](https://user-images.githubusercontent.com/71229951/189194616-bbc3ab87-b598-4015-8c06-0725612684aa.png)


* Using these, the project was to set up this (linked below) packet tracer file.

 
 ![image](https://user-images.githubusercontent.com/71229951/189194984-a706cd0b-8f35-4f74-b53f-13401b06145d.png)
 


## ## Process

* Add all of the Vlans to the databases on the switches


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
