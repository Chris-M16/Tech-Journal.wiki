# Objectives

* Learn how to setup a DHCP server to save time for future labs
* Lean commands to speed up the process of working in packet tracer.

## Lab Process


*  **Configure the DHCP Server**

    1. This lab uses the packet tracer from the previous lab
    2. Drag a server into your environment next to the East-Core switch.
    3. Give this server an IP address and gateway according to the MGMT VLAN. Also, rename the machine to DHCP-01.
    4. Configure an unused port on the East-Core switch to MGMT VLAN.
    5. Connect the server to the port you just assigned.
    6. Remember you have to set up the VLAN to have an IP address and mask. For this specific VLAN we used VLAN 1 and this is a special case where you have to enter *"no shutdown"* after configuring the IP and subnet mask.
    7. On the server access the services tab and select DHCP.
    8. First enable DHCP and then we will edit serverpool to follow the information of the MGMT VLAN as that is what the DHCP server is using.
    9. To do this change the starting IP address, subnet mask, default gateway, and hosts.
    10. After updating that information press *SAVE* which will update the previous record.
    11. You will do the same thing for all the other VLANs. The important part for these is to update the pool name first. This will prevent you from overwriting a previous pool's information. 
    12. Then you provide the appropriate IP, subnet, gateway, and hosts.

* **Test the DHCP Server**

    1. To simply test this, add a computer and connect it to the switch that the DHCP server is connected to. 
    2. Make sure the port you assigned this computer to is connected to the right VLAN.
    3. In the configuration of the machine select DHCP, as opposed to static. 
    4. You should see this info update. If not go to the cmd and enter "ipconfig /renew".

* **Configure DHCP Relay**

    1. To do this we will be in the East-Core switch.
    2. In here you have to execute the following two commands for every VLAN across the entire network:
        1. "(config)interface vlan x" where x is the vlan number
        2. "(config-if)ip helper-address x.x.x.x" where x.x.x.x is the IP address of the DHCP server.
    3. Repeat this for every VLAN.

* **Configure Clients to use DHCP**

    1. This step was just the process of updating all endpoint devices to use DHCP that were previously assigned Static addresses.


## Important Aspects to Remember

* **How to create pools**
    * To create a new pool you need to access your Server with DHCP enabled. 
    * Go to services of the Server and select DHCP
    * In here you can provide the information for the pool you want. Make sure to use a unique pool name and to provide appropriate information for hosts, subnet, IP, and default gateway.
    * Then make sure to click ADD. This adds/creates a new pool. If you click save it will update a previous pool if it has the same pool name
* **Working with serverPool**
    * serverpool is the default pool that the DHCP server uses.
    * It is important to remember this and configure it according to the DHCP server information.
* **Assigning ip helper addresses**
    * IP Helper allows us to set up communication through other VLANs using different subnets.
    * To assign it you need to enter the following two commands:
        * "(config)interface vlan x" where *x* is the vlan number
        * "(config-if)ip helper-address x.x.x.x" where *x.x.x.x* is the DHCP server address.
    * Repeat those two commands for each VLAN.
    * Also note that these only need to be entered in your router. Which in some labs may be a switch acting as a router.
* **Any issues you encountered**
    * One small issue I encountered was an oversight of setting the subnet mask of the DHCP server which prevented it from returning DHCP packets.