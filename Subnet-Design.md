# Objectives

*  Design a Network for a school and build it in Packet Tracer

## Lab Process


*  **Design Addressing**

    1. We were given a table of Vlans and hosts needed for each VLAN. We then gave each one an appropriate Network, Netmask, and Router Address based on the Network of 10.10.0.0/16.
    2. This is the link to my final table, https://docs.google.com/spreadsheets/d/1RqbvYIdGnjCqjlPhwfYNRWf38Pmn53ASd_86PQJf3G8/edit?usp=sharing 

* **Building the Network in Packet Tracer** (We used a packet tracer file with machines and switches laid out already)
    1. **Edge Configuration**
        1. Add 100(FacStaff), and 110(Student) VLAN to all switches. Also, add 130(Lab1) to the East switch, and 140(Lab2) to the West Switch.
        2. Assign ports 4-12 to VLAN 100, and ports 13-20 to VLAN 110 on all edge switches. Assign ports 21-24 to 130 on East switch, and assign 21-24 to 140 on West Switch.
        3. To assign ports quickly use the following commands in order. First use "(config)interface range FastEthernet 0/x-y" where x-y is the port range (4-12). Then use "(config-if-range)switchport access vlan x" where x equals the VLAN # (100). It is important to enter "exit" before doing another so that you are back to the "(config)" prompt.
    2. **Configure End User Devices**
        1. Assign FacStaff PC's IPs from VLAN 100. Set the netmask and gateway accordingly as well.
        2. Assign Student PC's IPs from VLAN 110. Set the netmask and gateway accordingly as well.
        3. Assign Lab PC's appropriate IPs. Set the netmask and gateway accordingly as well.
    3. **Connect Devices to Edge Switch using copper cable and assign appropriate ports**
    4. **Configuring Trunking**
        1. On the CORE switches add VLANs 100,110,130, and 140 to the VLAN database.
        2. Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate VLANs on both.
        3. Configure Trunk ports for EDGE switches by configuring FastEthernet 0/1 as a trunk port with the appropriate VLANs.
    5. **Connect Edge Switch to Core**
        1. Using Cross-over cables connect the edge switch and core switch trunk ports.
    6. **Enable Routing**
        1. We only assign routing to one switch which we used the East-Core Switch for.
        2. The first command to enter is, "(config)ip routing". This enables routing on the switch
        3. Then we can assign addresses and netmasks to each vlan by doing the following, first enter "(config)interface vlan 1x0", then enter "(config-if)ip address 10.10.x.x 255.255.x.x" fill the x's in with the appropriate value for each command, and take note of the mode you are in (config) or (config-if). 
        4. Repeat the step above for every VLAN
    7. **Configure East-West Trunk**
        1. Configure Gigabit Ethernet 0/1 on East and West core switches as a trunk port for the appropriate VLANs.
        2. Use a copper cross-over cable to connect these trunk ports.
        3. After this everything should be able to communicate. Cross VLAN, cross east/west, cross east/west and cross VLAN.

## Important Aspects to Remember

* Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
    * You can tell what mode you are in by what is in the "()". Usually we see "(config)".
    * You navigate into different modes by using different values. The ones we used were "interface...." which goes to "(config-if)" and "interface range...." which goes to "(config-if-range)".
* Commands to create VLANS on switch
    * I created VLANs by using the GUI which you provide a name and number for
    * Assigning these to a range of ports is way easier using the folowing two commands (make note of the mode that each command is in):
         * "(config)interface range FastEthernet 0/x-y" where x-y is the port range (4-12)
         * "(config-if-range)switchport access vlan x" where x equals the VLAN # (100)

* Setting access and trunk ports on switch
    * To do this I used the GUI and simply assigned a port with the relevant mode.
    * Just for good practice I only selected the VLAN's we created and got rid of all the default ones.

* Configure interfaces in "ranges"
    * This was discussed in created VLANs on a switch