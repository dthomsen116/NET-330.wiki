## Goal 

![image](https://user-images.githubusercontent.com/71229951/196047143-c1815d76-87e3-4978-8cfa-0489604a4adb.png)



## Configs


### Config the Router 1 (R1)

![image](https://user-images.githubusercontent.com/71229951/196047261-f9b90b68-abbc-4b34-8964-adca62aaff8f.png)

### Config the Router 0 (R0)

![image](https://user-images.githubusercontent.com/71229951/196047271-5f9bd282-5ef5-4378-b638-97d8faafab1d.png)


### Config Routing

For Router 1:

* `R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`

For Router 2:

* `R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2`

### Config Static Nat on R1

* Define "inside" and "outside" for the NAT interface

![image](https://user-images.githubusercontent.com/71229951/196047400-67ab1486-2c6d-423b-9f53-6522478e141a.png)

* Create a Static Rule

`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`

## Testing

* Should Now be able to access the 50.0.0.1 Webpage on any desktop

![image](https://user-images.githubusercontent.com/71229951/196047527-604d3285-8469-4675-88b0-70ff312fce59.png)


## Useful Commands

* `configure terminal`

> Puts the user in config mode for the router terminal

* `interface fastethernet 0/0`

> gives the user access to the fe0/0 interface in the CLI

* `no shutdown`

> Keeps the port open and on

* `ip route 30.0.0.0 255.0.0.0 20.0.0.1`

> Enables routing throughout the two routers. (use: ip route (switch addr, subnet mask, router address))

* `ip nat inside/outside`

> Sets the Inside and Outside for NAT interfaces 

* `ip nat inside source static 10.0.0.2 50.0.0.1`

> setting a static rule for NAT


## Issues We Ran Into
* N/A

> Was a pretty easy lab with smooth sailing