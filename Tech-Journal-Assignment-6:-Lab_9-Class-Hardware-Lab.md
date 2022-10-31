# Goal 

**This is a Group Lab - with each group setting up their own Router**

**Goal: In conjunction with configuring the network in Packet Tracer - as a class, we will build a similar network using hardware. Working in a group, you will be responsible for configuring one of the routers.**

# Setup

### IP Assignments

![image](https://user-images.githubusercontent.com/71229951/197598191-c6090f7b-d5f8-45b8-857a-4815f883b56b.png)


### Network Diagram

![image](https://user-images.githubusercontent.com/71229951/197598144-e1cf9adb-c1e9-4d93-a2fc-8e1f431ed1ee.png)


# Config

* Set Hostname

* Set the IP addresses 

> West -> Data Center: 10.17.1.34/30

> West -> WestSwitch: 10.17.40.1/24

> Kali Box: 10.17.40.2/24

## Config OSPF

* Turn on OSPF

* Set addresses and areas 

## Config Kali Box

* Set IP address via nmtui

* Plug into the Router

* Ping Gateway and make sure it works

* Ping Other computers on the network to test 

# Screenshots

## Setup Config

![](https://user-images.githubusercontent.com/71229951/197599508-265f2465-6950-4f0b-8206-99984a75518a.png)

## OSPF

![](https://user-images.githubusercontent.com/71229951/197600331-bfed664c-0599-4eb7-839c-a71356e70ceb.png)

## Testing Pings

![](https://user-images.githubusercontent.com/71229951/197602064-df2166e1-f112-4865-b6fd-5d06048bc5f2.png)

## show ip route

![](https://user-images.githubusercontent.com/71229951/197602602-8fe80020-a1d1-4da1-aac8-3eeff4f4b742.png)


# Commands

* `router ospf 1`

> Allows router to use OSPF routing

* `network (x.x.x.x - ip adress) (x.x.x.x - wildcard mask) area 0`

> sets the addresses and the areas to use for OSPF

# Issues We Ran Into

N/A - Pretty Smooth Sailing
