# Objectives

* Work with PAT and NAT in Packet Tracer
* Configure all PCs to use a private address from a given subnet and use 30.0.0.120 as the shared public IP for all of them.

## Lab Process

*  **Configure Router Interfaces**

    1. On Router 1: FE 0/0 192.168.0.1/24 and Serial 0/0/0 30.0.0.1/8
    2. On Router 2: FE 0/0 20.0.0.1/8 and Serial 0/0/0 30.0.0.2/8
    3. Refer to lab 6-1 for more step-by-step commands.

*  **Configure Routing**
    
    1. On Router 1 enter, 'ip route 0.0.0.0 0.0.0.0 30.0.0.2'

*  **Configure PAT on Router 1**

    1. Define the Inside and Outside interfaces
    2. Create an IP address pool named test for the Public IP addresses that the clients will use.
         1. R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
    3. Create an access-list that defines what IP's can use the Public IP pool test
         1. R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
    4. Assign pool and access rule to interface with nat statement
         1. R1(config)#ip nat inside source list 1 pool test overload


## Important Aspects to Remember

* **Configuring PAT**
    * Determine the Inside and Outside interfaces
    * Create and address pool that determines the public IP's and the IP pool (in the case of this lab one IP) and then the netmask
        * R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
    * Create an access-list that defines what internal IP's can use the Public IP pool
        * R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
    * Assign the pool and access rule to interface with nat
        * R1(config)#ip nat inside source list 1 pool test overload
    * Note test is the name of the pool that was created. Overload states that the IP can be used by many clients. 
    * You can check that PAT was configured properlyu by checking the NAT table by using, 'R1#show ip nat translations'.