## Goal 

![image](https://user-images.githubusercontent.com/71229951/196067694-9b8329e6-34c1-4162-a4b6-3d87eff6279f.png)

## Setup

![image](https://user-images.githubusercontent.com/71229951/196067799-ae44c3fd-4221-435b-b376-6fddc70af236.png)

## Configs


### Config the Router interfaces

* Same commands as last lab to set up the two routers:

>  * FE 0/0 `ip address 192.168.100.1 255.255.255.0`

> `ip nat inside`


>  * FE 0/1 `ip address 219.93.144.1 255.255.255.0`

> `ip nat outside`


### Create Address Pool

`CC-Border(config)#ip nat pool test 219.93.144.120 219.93.144.120 netmask 255.255.255.0`

* Create an access-list

> `CC-Border(config)#access-list 1 permit 192.168.1.0 0.0.0.255`

> `CC-Border(config)#access-list 1 permit 192.168.3.0 0.0.0.255`

> `CC-Border(config)#access-list 1 permit 192.168.7.0 0.0.0.255`

* Take the command from the last lab to assign pool and access rule

> `CC-Border(config)#ip nat inside source list 1 pool test overload`


### Config NAT so BT server can access Ireland

* `CC-Border(config)#ip route 192.168.7.0 255.255.255.0 219.93.144.2`

* `CC-Border(config)#ip nat inside source static 192.168.7.11 219.93.144.120`


## Testing

* Should Now be able to access the web server from the BT server

![image](https://user-images.githubusercontent.com/71229951/196069438-d9fb85fa-98fd-4175-b207-1f94de22461a.png)


## Useful Commands

* all listed on the other labs 6-1 & 6-2

## Issues Ran Into
* I had an issue where I was unable to connect to the web server from the BT server. I had changed the final command a few times to make sure that command was right. I then also made sure I typed in the proper address to open the web server (http://219.93.144.120 and not http://192.168.7.11)
