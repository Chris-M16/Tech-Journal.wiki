## Setup

**GROUP: West** 

Grab:
3 switches 
3 power cables 
1 console cable 
4 ethernet cables 
3 workstations

![image](https://user-images.githubusercontent.com/71137013/192342203-47c11920-dee4-4a85-b652-4664376a186a.png)


**Boot up 2 Workstations in Kali**

## Config the MLS (MultiLayer Switch)

* Turn both Work Stations off in order to boot up in Kali off a USB (spam F10 after you power the PC on)

* Hit Enter, when initial boot is complete, and choose the last option in the list starting with UEFA

* Set hostname to West-MLS

* Create the appropriate 100 and 110 VLANs for the West side 

* Configure Trunk Ports for the edge switches

> Before setting switchport trunk mode, you need to configure the “encapsulation” (using the command listed below)

* Save the config

## Config the North-West and South-West Edge Switches

* Set Hostname

* Set up VLANs through the CLI (commands below)

* Assign Access Ports

* Save Config

## Connect the Kali Workstations

* Use ethernet cords to plug in the workstations to the switches

* Set proper IP and Subnet Mask

## Useful Commands

* (config)ip routing 

> turns on routing on multilayer switches

* (config)interface vlan 100 

> brings you into vlan interface config mode

* (config-if)ip address 10.25.100.1 255.255.255.0 

> set the ip address of 10.25.100.1 for vlan 100 on a routing switch

> This only needs to be set on the router-switch acting as the gateway for the vlan

* (config-if)switchport trunk encapsulation dot1q

> This defines how the packets are “tagged”

* (config-if)copy run start

> apply settings 

## Screenshots

![IMG-4077](https://user-images.githubusercontent.com/71229951/192355150-dfc1fbed-aa4f-485d-8f82-97314501a511.jpg)

![IMG-4076](https://user-images.githubusercontent.com/71229951/192355167-20c8cfe9-0c5c-4b2d-949c-5acdc4e5e477.jpg)


## Sources Used

_https://community.cisco.com/t5/networking-knowledge-base/how-to-configure-vlans-on-the-catalyst-switches/ta-p/3131780_ 

_https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst_digital_building_series_switches/software/15-2_5_ex/configuration_guide/b_1525ex_consolidated_cdb_cg/b_1525ex_consolidated_cdb_cg_chapter_0110101.pdf_

## Issues We Ran Into

* The switch we grabbed had a pre-existing password so we had to reset this back to the default settings before  updating them to our own. 

* The Kali Boxes is unable to ping the Gateway. To resolve this we had to check all of the configs and we realized the port was not in trunk mode. 