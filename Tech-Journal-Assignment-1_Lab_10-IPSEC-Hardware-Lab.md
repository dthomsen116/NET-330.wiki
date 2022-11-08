## Goal 

**Recreate this using physical routers**

![image](https://user-images.githubusercontent.com/71229951/200625142-25170523-5651-4bf2-a5da-03acc4f7d3a0.png)

## Setup

Grab:
* 3 Routers

* Lots of Ethernet Cables

* Two Kali Boxes to use as end users as well as managing the Router GUI

## Config Routers

* Using the Kali Boxes, we navigated to 192.168.1.1 on a browser to manage the router from the GUI

* First step in the GUI was to properly label the interfaces so that they match the networks listed in the diagram. 

### Router Interfaces

A Note: all routers ETH0 is set by default to 192.168.1.1/24 

**CHAMPLAIN** 

* ETH1

> 216.93.144.1

* ETH2

> 172.16.84.1

**VTEL** 

* ETH1

> 216.93.144.2

* ETH2

> 140.230.18.2

**MIDDLEBURY** 

* ETH1

> 192.168.25.1

* ETH2

> 140.230.18.1

**IMPORTANT NOTE:** Don't forget to add into the Champlain and Middlebury Routers the address for the VTEL router. 

## Setting up IPSEC

* This was a fairly easy step. Simply go into the VPN tab and Click IPSEC

* Fill out the peer-to-peer connection using the GUI (Screenshot Below)

* Test to see if it worked by trying to ping the other end user (Kali Boxes) 


## Useful Commands

`show vpn ipsec sa`

> Shows the IPSEC config

## Screenshots

![unnamed](https://user-images.githubusercontent.com/71229951/200626153-a5c9aa59-e311-4bfd-b88e-797f959229bd.jpg)

![unnamed](https://user-images.githubusercontent.com/71229951/200626195-e3f7171c-5b11-4977-b45c-81d291701e2b.jpg)

![unnamed](https://user-images.githubusercontent.com/71229951/200626229-985ceaed-d361-4064-a9c8-3fc8e2f3953a.jpg)

![unnamed](https://user-images.githubusercontent.com/71229951/200626351-135c7117-80b5-4d88-8a13-bb3964218c22.jpg)

![unnamed](https://user-images.githubusercontent.com/71229951/200626382-645fe363-f90c-4d42-b07b-31fba9fb4dcd.jpg)

_(^^The name was left by the previous group who used the router, but we thought it was funny so we kept it)_

![unnamed](https://user-images.githubusercontent.com/71229951/200626411-85293217-72fb-42f1-9433-d5098a91e5b1.jpg)



## Issues We Ran Into

* Didn't set the router's next hop so the setup didn't work properly. Worked fine after fixing that. 
