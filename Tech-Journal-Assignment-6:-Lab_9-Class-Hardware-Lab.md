# Goal 

**This is a Group Lab - with each group setting up their own Router**

**Goal: In conjunction with configuring the network in Packet Tracer - as a class, we will build a similar network using hardware. Working in a group, you will be responsible for configuring one of the routers.  **

# Setup

### Network Diagram

![image](https://user-images.githubusercontent.com/71229951/199079294-0b6b5723-f5dc-47fa-a69e-cbfb9b2b931d.png)

# Config

* Write Erase to start fresh

* Set Hostname

* Set the IP addresses 

> FE 0/0: 192.168.1.2/30 

> FE 0/1: 192.168.3.2/30

## Config BGP

* Turn on BGP

* Define Router instance

* Identify Peers/Neighbors

* Advertise Network (See Commands)



# Screenshots

## Setup Config

![](https://user-images.githubusercontent.com/71229951/197599508-265f2465-6950-4f0b-8206-99984a75518a.png)



# Commands

* `router ospf 1`

> Allows router to use OSPF routing

* `network (x.x.x.x - ip adress) (x.x.x.x - wildcard mask) area 0`

> sets the addresses and the areas to use for OSPF

# Issues We Ran Into

N/A - Pretty Smooth Sailing
