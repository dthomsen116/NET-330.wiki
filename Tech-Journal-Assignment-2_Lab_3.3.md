# Lab 3-3: DHCP Server in Packet Tracer


## Common Responses

This lab focused on configuring a DHCP Server in Packet Tracer to assign IP's to laptops and workstations.


## Process

* Using The Subneting table from last week, Configure the DHCP Server

> * Enable DHCP

> * Create a Pool for each VLAN according to your Subnet Table

* Test that the new DHCP server works properly

> * Done by adding a workstation and seeing if the DHCP address given is correct

* Config the DHCP relay

> * Using the ip helper-address command, inform the core switch of where the DHCP server is so it can be utilized

> * Do this for each VLAN

* Config the Clients to use DHCP

> * Go into the client's settings and select DHCP

> * Wait to make sure this address is correct. 



## Useful Commands (Specific to Lab)

* ip helper-address - Tells the core switch where the DHCP or DNS server is so it can be used.

* ipconfig /renew - renews the ip address given from the DHCP



## Additional Tech Journal Notes

### How to create pools

* Navigate to the DHCP server config

* Enable DHCP Services

* Fill in the information for each specific pool to make sure it is properly configured for each VLAN

### Working with serverPool

* There are a few issues that can be avoided by simply making sure the Server pools are done properly

> * Make sure the Gateway, Subnet Mask, and Ip starting address are all correct so it doesnt malfunction later into the project

> * Make sure the Subnet Chart is correct so there are minimal issues while setting up and defining the pools

### Assigning ip helper addresses

* Assign the DHCP server an IP from the MGMT subnet

* This IP is the "ip helper-address"

* Tell the Core switch this by using the ip helper-address command 

* Repeat this step for all VLANs

### Any issues you encountered

I didnt have too many issues with this lab. The issues I had run into were mainly just small formatting ones within the Server Pools or within commands being entered into the CLI.
