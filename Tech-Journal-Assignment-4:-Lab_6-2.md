# Lab 4-2: Small Enterprise-Class Lab


## Common Responses

This lab focused on designing and building a small enterprise network (in Packet Tracer) for a community healthcare facility.


## Process

### Plan the Subnet

* Create a new subnet using 10.16.0.0/8 (The second octet is a variable for each student, I used 16)

* Make a table including:

> * Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)

> * "Counseling" VLAN used by mental health practice (150 IPs)

> * "Office" VLAN used for administrative staff (300 IP's)

> * "Visitor" VLAN used by patients and guests (300 IP's)

> * "Clinic" VLAN used for Dr.'s and Nurses (300 IP's)

Screenshot:

![image](https://user-images.githubusercontent.com/71229951/192163504-31cd9b1c-11c6-41fd-9629-7818d74cf793.png)


### Design the Network 

* Make the Border, Core, and Edge boundaries

> * Border/Distribution: Hospital Router 

> * Core: North-Core, South-Core, and Data-Center-Core switches

> * Core: Two Servers, DHCP and DNS

> * Edge: North Wing switch, South Wing switch, and Counseling Center switch (South Wing)

Screenshot of the network:

![image](https://user-images.githubusercontent.com/71229951/192163665-d1bac513-e642-4742-b12f-571b11a414ab.png)



### Build the Network

* Config the Border Router

> * Enable Routing

> * Add Vlans to router

> * Add IPs to VLAN interfaces

> * Config Trunk Ports to Core Switches

* Config the Core Switches

> * Add VLANS

> * Configure trunk ports to connect router and edge switch

* Config the Edge Switches

> * Assign 6 ports to Clinic

> * Assign 4 ports to Visitor

> * Assign 6 ports to Office

> **Use the _(config)interface range FastEthernet 0/x-y_ Command**

* Config The DHCP Server (make sure to enable DHCP Services)

> * Assign the Proper IP address from MGMT Subnet

> * Create all the DHCP Pools (As explained in the last lab)

> * Connect server to Data Center Core switch

> * Use the _ip helper-address_ command

* Config the Clients for the North Wing Edge

> * With a working DHCP, this should be pretty easy (where I had run into issues: See the Issues section)

> * Using the ports assigned, the clients should automatically get the proper IP addresses

* Config the DNS (make sure to enable DNS Services)

> * Assign the Proper IP address from MGMT Subnet

> * Connect to Data-Center-Core Switch 

> * Create A records (dns.sixteen.com for DNS; dhcp.sixteen.com for DHCP)

> * Update DHCP to resolve the DNS to the Clients


## Useful Commands (Specific to Lab)

All commands have been mentioned previously

## Additional Tech Journal Notes
 
N/A

## Any issues you encountered

I had a few issues all relating to the setup of the DHCP and DNS servers.

* While setting up, the DHCP server was giving me incorrect addresses.

> * The remedy was to make sure that the VLANs were all set up on all the switches, as well as making sure the helper address command was used properly.

* I had also run into issues with DNS not working

> * This was solved easily because the issue was I forgot to add the DNS server into the DHCP settings so the clients didnt even have the DNS address. After adding it to the DCHP settings, It was remidied. 

