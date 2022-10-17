# Goal 

**This is a Group Lab - with each group setting up there own edge switch and Distribution Router**

**Goal: Have PC's on both of your group's internal VLANs access the public web server**

![image](https://user-images.githubusercontent.com/71229951/196242856-870c5f54-4b34-4bc5-9e1e-7afce977736e.png)



# Setup

### Subnet/VLAN Assignments

![image](https://user-images.githubusercontent.com/71229951/196242255-946fd6a4-8ce6-4eac-9aeb-a199055fad4f.png)

### Backbone IP Assignments

![image](https://user-images.githubusercontent.com/71229951/196242381-d9e5c7fd-2dbd-4e5e-a4b8-0e5fcebc9f5d.png)

### Network Diagram

![image](https://user-images.githubusercontent.com/71229951/196242417-2aff7ae3-c159-49c4-854e-5141e72d74a7.png)


# Config

## MLS Config

* Set Hostname

* Made VLANs 200 & 210 on the MLS

> Set the IP address ranges and masks

> VLAN 200: 172.16.20.0/24

> VLAN 210: 172.16.21.0/24

* Set the default route to 153.104.1.1

* Configure Trunk Port for the other edge switch


## Edge Switch Config

* Change Hostname

* Set Trunk Port and Access Ports

> `switchport trunk encapsulation dot1q`

> `switchport access vlan 200 & switchport access vlan 210`

* Set the default route to 153.104.1.1

* Configure Trunk Port for the MLS



## Screenshots

### Setup

![](https://cdn.discordapp.com/attachments/974772975268134965/1031627634959990884/IMG_8028.jpg)

### Webpage

![](https://user-images.githubusercontent.com/71229951/196260293-9ab6f960-e380-4143-97a1-4ffb3c5edbe9.png)

![](https://media.discordapp.net/attachments/974772975268134965/1031642680863752262/8ED1C28E-79E5-4BB1-914E-6A43657CE242.jpg?width=1005&height=1340)

### Config 

![image](https://user-images.githubusercontent.com/71229951/196260701-d25b82ce-4cbe-41ae-acdc-3284f52cd8a4.png)

![image](https://user-images.githubusercontent.com/71229951/196260780-66230fb2-ff8c-440f-a2f7-f3f8ba19ef61.png)

![image](https://user-images.githubusercontent.com/71229951/196260941-89bf3d0b-ffc3-4440-afc9-fecae8e0ee17.png)


## Issues We Ran Into

* The Kali box is unable to ping the default gateway. 

> Checked the `show run`, there was leftover configs from the last lab that it was used for. Clearing them and trying again. 

![](https://cdn.discordapp.com/attachments/974772975268134965/1031627634397937694/IMG_8027.jpg)

* We were unable to ping the default gateway of the web server

> Edited the config for the ip route command

> Getting rid of all ip routes and adding in just the right one. 

> switched the port back to an access port

> ip routing was off.
