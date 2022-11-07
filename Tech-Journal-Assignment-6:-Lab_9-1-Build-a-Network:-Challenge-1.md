# Goal 

**Goal: Foster 202 Co. has a main office in Burlington and a smaller office in Montreal.  They are connected by a T1 Serial link.**

# Setup

### Network Diagram

![image](https://user-images.githubusercontent.com/71229951/200351700-1f479fa1-7223-4066-a01b-90c9a5ab1598.png)

# Config Routers

## Config BTV-Router

* Set Hostname

* Set the IP addresses 

> FE 0/0: 172.16.10.1/24

> Serial 0/1/0: 172.16.0.1/24

* Setup OSPF

> default-information originate

> `network 172.16.10.0 0.0.0.255 area 0`

> `network 172.16.0.0 0.0.0.3 area 0`

## Config BTV-MLS

* Set Hostname

* Set up Vlans

> `vlan 5`

> `name users`

> `vlan 6`

> `name DC`

* Set up IP

* VLAN 5 Interface

> ip address 172.16.5.1 255.255.255.0

* VLAN 6 Interface

> ip address 172.16.6.1 255.255.255.0

* VLAN 10 Interface

> ip address 172.16.10.1 255.255.255.0

* Set OSPF

> router ospf 1

> network 172.16.5.0 0.0.0.255 area 0

> network 172.16.6.0 0.0.0.255 area 0

> network 172.16.10.0 0.0.0.255 area 0

## Config MTL-Router

* Set Hostname

* Set the IP addresses 

> FE 0/0: 172.16.20.1/24

> Serial 0/1/0: 172.16.0.2/30

* Set up OSPF

> router ospf 1

> network 172.16.20.0 0.0.0.255 area 0

> network 172.16.0.0 0.0.0.3 area 0



# Commands

No New Commands
 
# Issues We Ran Into

N/A - Pretty Smooth Sailing
