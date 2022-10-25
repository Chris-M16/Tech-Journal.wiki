# Objectives

* Configure OSPF on a small enterprise network with 4 routers

## Lab Process

*  **Configuring Machines**

    1. The network was already laid out and connected. We had to provide each port with appropriate IPs, and hostnames.
    2. On each machine provide appropriate IP information according to the table and change the hostnames accordingly.

*  **Configuring OSPF**

    1. On each router configure OSPF.
    2. The command to start ospf is, router ospf 1.
    3. After this in #(config-router), enter network _networkAddress_ _wildcardMask_ area 0. 
    4. For each device/subnet connected to that router you need to perform the above command.


## Important Aspects to Remember

* **Configuring OSPF**
    * Enable OSPF = router ospf 1
    * Tell OSPF to advertise directly connected networks = network _networkAddress_ _wildcardMask_ area 0
    * To check the table of the router to see if OSPF connections are being made enter, sh IP route. Look for any connection that has an O in the first column and that is an OSPF connection.