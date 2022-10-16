## Goal 

![image](https://user-images.githubusercontent.com/71229951/196048266-8ce0adf9-4662-42a8-943e-c87e59df68a0.png)

## Setup

![image](https://user-images.githubusercontent.com/71229951/196048291-ecb54d4f-a940-42e3-bbd7-71c03beb1d96.png)


## Configs


### Config the Router interfaces

* Same commands as last lab to set up the two routers:

>  * On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8

>  * On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8


### Config the Routing

* On R1: Set the default route to router 2

> `ip route 0.0.0.0 0.0.0.0 30.0.0.2`


### Config PAT on R1

* Define the Inside and Outside Interfaces

> using the `ip nat  inside/outside` command

* Create an Address Pool named "test"

> `R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

* Assign pool and access rule to interface with nat statement 

> `R1(config)#ip nat inside source list 1 pool test overload`



## Testing

* Should Now be able to access the web server 20.0.0.2 from any of the pcs

* Access the page from multiple devices and screenshot the NAT table to show connections

> ![image](https://user-images.githubusercontent.com/71229951/196048660-a0741e9c-e644-442f-8138-6799a87c71cb.png)

## Useful Commands

* `R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`

> Creates the NAT pool

* `R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255`

> creates an access list defining who can use the IP pool "test"

* `R1(config)#ip nat inside source list 1 pool test overload`

> basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside".

* `sh ip nat translations`

> shows the NAT table 


## Issues Ran Into
* N/A

> Was a pretty easy lab with smooth sailing