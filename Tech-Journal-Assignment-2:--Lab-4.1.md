# Lab 4-1: Console to Cisco Multi-Layer Switch


## Common Responses

This lab focused on configuring a Physical Switch using the Cisco Interface through Putty

## Process

* Plug in the Switch to the Workstation

* Go into device manager and figuire out which port it is using
 
* Open Putty and use a serial connection

Screenshot:

![image](https://user-images.githubusercontent.com/71229951/192162076-59f40905-c39e-474d-9b6e-bee87369d324.png)

> The highlighted section should be COMx (where x is the port mentioned earlier from device manager)

## Config

* Don't use setup wizard

* Enter priveledged mode (type _enable_ )

* Use the command _write erase_ which will erase all files and the NVRAM file system

* Type _reload_ then _no_ when prompted to save the config (will just reset the current config)

* After the reboot, say no to setup wizard

* Type _show run_ with priveledged mode

* Use the hostname command to rename the switch, then use the _show run_ command again to review the settings and see the new hostname.





## Useful Commands (Specific to Lab)

* write erase - erases all saved information on the switch

* reload - reboots the device and loads the changed settings

* show run - shows the configuration of the switch

* hostname - changes the name of the host device

## Additional Tech Journal Notes

N/A

### Any issues you encountered

We had little to no problems following this lab's instructions and were able to recreate it without any major issues. 
