# Lab Introduction

The goal of this lab was to install and configure Linux DHCP services on our previously set up DHCP01 server.

## Lab Process


*  **Prelab**

    This lab could be performed by installing Putty or by using ssh in powershell. I opted to use ssh in powershell.


*  **Connecting**

    1. Connect using the SSH command.
    2. log in as the prompts suggested.


*  **Installing DHCP**

    1. To install use, 'sudo yum install dhcp'. Answer yes to prompts.


*  **Configuring DHCP**

    1. To begin you need to be the root user. To do so enter 'sudo -i'
    2. Next you need to edit '/etc/dhcp/dhcpd.conf'. Use VI to do so.
    3. In here you will include the subnet, the netmask, option routers, option subnet-mask, option domain-name, option-domain-servers, range. Formatting needs to be exact. (access the lab 4 instructions to see on page 6)


*  **Starting DHCP**

    1. To start DHCP enter, 'systemctl start dhcpd'.
    2. To enable the service so that it starts when the client starts to enter, 'systemctl enable dhcpd'
    3. The final step is to add DHCP to the firewall. This is done by entering, 'firewall-cmd --add-service=dchp --permanent'. After this you need to enter, 'firewall-cmd --reload'. This will now be set up as long as each of those returned 'success'.


*  **Setting up Windows Device to Use DHCP**

    1. This step is quite straightforward. Go into your IPv4 configuration on your Windows device. In here the first circle you see says, 'Obtain an IP address automatically'. The only other thing to do is select, 'Obtain DNS server address automatically'. Select these two circles and your device will be set up with DHCP.

## Deliverable Requirement
### Explore 3 other items related to DHCP

*  **Hostname**  -  The Hostname parameter is used to record the string of the hostname.
*  **Root Path**  -  Path name for root disk
*  **Address Time**  -  Address Lease time