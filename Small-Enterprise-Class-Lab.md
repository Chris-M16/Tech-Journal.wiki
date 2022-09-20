# Objectives

* Create a small enterprise from scratch
* Lean how to use DNS on packet tracer

## Lab Process

*  **Design**

    1. Subnet the network with the given information. Create a table with the Network address, subnet mask, VLAN ID, VLAN name, host range, default gateway, and DHCP pool range.
    2. To aid yourself add lines to separate the different layers, border, core, and edge.
    3. Use a 3560 Multilayer switch as the Border/Distribution router/switch
    4. Use 2960's for the rest of the switches (core and edge)
*  **Build**

    1. Add all the VLANs to every router.
    2. On the 3560 Multilayer switch enable routing and add IP addresses to the VLAN interfaces.
    3. Configure trunk ports on all switches to connect to one another.
    4. Assign the appropriate number of ports to the corresponding VLAN on Both North and South Edge switches.
    5. Connect the network accordingly. Router to core switches. Core switch to edge switches.
    6. Configure your DHCP server normally. Connect this to the network
    7. Add another server for DNS.
    8. Configure this machine accordingly and in services enable DNS.
    9. In here provide a name and address to create A records. An example name is 'ns.eleven.com'. 
    10. After the DNS server was configured accordingly open the DHCP server
    11. In the DHCP server for each server pool provide the DNS address as the IP of the DNS server.
    12. If you had any previously connected endpoints using DHCP they do not have updated information from DHCP.
    13. To update release and renew the information, you should now be able to use nslookup to resolve hostnames and IPs.


## Important Aspects to Remember

* **Packet Tracer Notes from this Lab**
    * Remember to add VLANs to a switch's database before trying to assign them to a port.
    * You can set your file to auto backup by going to Options - Preferences - Miscellaneous and setting Auto File Backup. Make sure to name the file for this to work.
    * Adding shapes and lines can be annoying so use them minimally.
* **Issues**
    * Remember to confirm the configuration of servers running DHCP/DNS.
    * Any endpoint device that has a previous DHCP lease needs its information to be released and renewed to be updated. This is a common issue when changing something like the DNS address.
    * Remember to exclude IPs that are in use from the range and total hosts needed for the DHCP pool.