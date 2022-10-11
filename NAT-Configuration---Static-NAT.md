# Objectives

* Begin working with NAT in Packet Tracer
* Masquerade the source IP of a server to use static mapping for the public IP.
* Configure NAT on Router 1 to translate the web server's local IP to a public address.

## Lab Process

*  **Configuration of Router Interfaces**

    1. For both routers configure the hostname, FastEthernet 0/0's interface, and serial 0/0/0's interface.
        1. Router>enable
        2. Router#conf t
        3. Router(config)#hostname _hostname_
        4. _hostname_(config)#interface FastEthernet 0/0
        5. _hostname_(config-if)#ip address _ip_ _mask_
        6. _hostname_(config-if)#no shutdown
        7. _hostname_(config-if)#exit
        8. _hostname_(config)#interface serial 0/0/0
        9. _hostname_(config-if)#ip address _ip_ _mask_
        10.  _hostname_(config-if)#no shutdown
    2. On Router 0 set the clock rate to 64000 and the bandwidth to 64 for the serial 0/0/0 interface.
        1. R0(config)#interface serial 0/0/0
        2. R0(config-if)#clock rate 64000
        3. R0(config-if)#bandwidth 64

*  **Configure Routing**

    1. On router 1 enter, 'R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1'
    2. On router 0 enter, 'R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2'

*  **Configuring Static NAT on Router 1**

    1. Define the inside and outside of the NAT interfaces
        1. R1(config)#interface fastEthernet 0/0
        2. R1(config-if)#ip nat inside
        3. R1(config-if)#exit
        4. R1(config)#interface serial 0/0/0
        5. R1(config-if)#ip nat outside
        6. R1(config-if)#exit
    2. Create the static rule by entering, 'R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1'

## Important Aspects to Remember

* **Commands**
    * bandwidth and clock rate are used within an interfaces config
    * within the config of an interface you can set the IP nat inside and outside by entering, 'ip nat inside/outside'