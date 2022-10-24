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

## Config OSPF

* Turn on OSPF

* Set addresses and areas 

## Screenshots

### Setup Config

![unnamed](https://user-images.githubusercontent.com/71229951/197599508-265f2465-6950-4f0b-8206-99984a75518a.png)

### OSPF

![unnamed](https://user-images.githubusercontent.com/71229951/197600331-bfed664c-0599-4eb7-839c-a71356e70ceb.png)

## Commands

* `router ospf 1`

> Allows router to use OSPF routing

* `network (x.x.x.x - ip adress) (x.x.x.x - wildcard mask) area 0`

> sets the addresses and the areas to use for OSPF

## Issues We Ran Into


