# Objectives

* Learn how BGP works and how to configure it

## Lab Process

*  **PreLab**

    1. Complete lab 9-1 so that general communication via VLAN's and OSPF is possible from User-Laptop & DataCenter-Station to Montreal Laptop.

*  **Basic Configuration**

    1. Turn on the appropriate ports for each router
    2. Assign a proper IP address and netmask to each port
    3. Assign OSPF only within Foster 202.
    4. Assign BGP to all routers accordingly.
    5. Work through one router at a time and check each step along the way via pings from an endpoint device.
    6. The BTV Router needs one extra step. Set the default route by entering, "IP route 0.0.0.0 0.0.0.0 192.168.2.1" in conf t. Also you need to run "redistribute ospf 1" in the bgp config.


## Important Aspects to Remember

* **Configuring BGP**
    * To enable bgp and enter its config enter, "router bgp ####" where the #### is the AS_Number of the router.
    * Set the network configuration by entering, "network x.x.x.x mask x.x.x.x"
    * Identify peers (routers with different AS_number) by entering, "neighbor x.x.x.x remote-as ####" where x.x.x.x is the IP of the port connected to the router and #### is the AS_number of the other router.
    * Identify all peers connected to each router
    * You can check BGP config by running, "show IP bgp summary"
    * Extra steps for BTV Router: Set the default route by entering, "IP route 0.0.0.0 0.0.0.0 192.168.2.1" in conf t. Run "redistribute ospf 1" in the bgp config.