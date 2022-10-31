# Goal 

**This is a Group Lab - with each group setting up their own Router**

**Goal: In conjunction with configuring the network in Packet Tracer - as a class, we will build a similar network using hardware. Working in a group, you will be responsible for configuring one of the routers.**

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

* Advertise Network 


(See [Commands](https://github.com/dthomsen116/NET-330/wiki/Tech-Journal-Assignment-6:-Lab_9-Class-Hardware-Lab#commands))

## Test Pings

* Ping 192.168.1.1 which is the Vermont ISP neighboring our network

![image](https://user-images.githubusercontent.com/71229951/199086695-8f8ae59a-a005-42b2-92dd-f088e5edc9b8.png)

* Ping 10.15.6.1 which is the Partner Company

![unnamed](https://user-images.githubusercontent.com/71229951/199085082-2e1fed86-e637-43d1-bb2a-29134e6fc6e9.png)

## Additional config

### MLS

![BTV-MLS](https://user-images.githubusercontent.com/71229951/199087442-1f83ee7a-64ae-429f-819f-b13fa95b2af8.PNG)

### Vermont ISP Config 

![image](https://user-images.githubusercontent.com/71229951/199087690-e515383d-5793-4a6d-bafb-5a2e0d2307c8.png)

### Vermont BGP

![image](https://user-images.githubusercontent.com/71229951/199087778-1e34a883-b9f9-4eaf-a9c2-9ee8a5db2f39.png)

### Partner Co. Config

![unnamed](https://user-images.githubusercontent.com/71229951/199088286-26d84f1e-18a6-417b-a7cf-da1a5d4d6066.png)

### Partner Co. BGP

![unnamed](https://user-images.githubusercontent.com/71229951/199088535-ab643750-13b2-40c3-b45a-f3238277792f.jpg)


# Screenshots

## Setup Config

### Show Run

![unnamed](https://user-images.githubusercontent.com/71229951/199085115-01261b3d-b0ac-4430-b879-14d24f3e3dbb.png)

### Show BGP

![unnamed](https://user-images.githubusercontent.com/71229951/199085132-9e78f55a-102e-47f8-976a-cdd206631fce.png)



# Commands

* Define Router instance

> `router bgp _AS-NUMBER-FOR-ROUTER_`

* Identify Peers/Neighbors

> `(config-router)neighbor "ip-of-peer" remote-as "as-number-of-peer"`

* Advertise Network

> `(config-router) network "network-address" mask "network-mask"`
 
# Issues We Ran Into

N/A - Pretty Smooth Sailing
