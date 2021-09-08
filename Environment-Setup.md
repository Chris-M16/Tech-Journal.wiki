# Lab Introduction

In this first lab, we set up our virtual environment. This environment will be used a lot in the course of this semester.


### **The goals of the lab are below:**
* Become familiar with your lab environment
* Configure your own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
* Configure a single Windows 10 Workstation to communicate with the Internet


## Lab Process


*  **Firewall Setup**

    1. **Configuring the network adapters** in vcenter. This was done by right-clicking on the firewall and going to settings. From here we had to change the second adapter from the default WAN to our custom LAN.
    2. **Assigning interfaces**. Before performing any tasks we double-checked that the MAC addresses matched up to confirm we had the adapter's set up correctly. Assigning the IP addresses to these interfaces is a bit tricky. The WAN setup only required us to fill out these fields: subnet mask, upstream gateway, IPv4 name server, and obviously the IPv4 address. The rest of the prompts are either answered with n (for no) or by pressing enter to skip. As for the LAN setup, we input the IPv4 address and the subnet mask. Once again, the rest of the prompts are either answered with n (for no) or by pressing enter to skip.


*  **Windows Workstation Setup**

    1. **Configuring the network adapter** in vcenter. This is the same as setting it up for the firewall. The only difference is there is only one network adapter. This is defaulted to WAN and needed to be changed to our custom LAN.
    2. **Changing Workstation Name.** This step is quite straightforward. Right-click on “This PC”, Click “Properties”, Click on “Change Settings”, Click “Change” next to “To rename this computer…”, Then type: wks01-"yourfirstname".
    3. **Changing Network Configuration.** This step requires you to go to the IPv4 properties and input the information (IP, subnet mask, gateway, and DNS server).


*  **PfSense GUI**

    1. To access this you enter the IP address of the firewalls LAN on your web browser. The login to the page uses the default username = admin , and the password = pfsense.
    2. The inputs we made going through PfSense: leave the setting checked to override the DNS server on PPP/WAN, Hostname: fw1-"yourfirstname", Domain: "yourfirstname".local, Primary DNS: 8.8.8.8, RFC1918 Networks:  Uncheck "Block private networks from entering via WAN", and setting a root password.

# Reflection

### Tricky Aspects

* Working in this firewall environment was new and confused me for quite some time in the beginning.
* Remembering how to create new users and edit their permissions.
* Working in the PfSense GUI.

### Terms

There were not any new terminologies introduced in this lab. However, there are some important terms to note.

* **Network Adapter**  -  In this lab referring to the connections (WAN and LAN). These are used to connect devices and connect to the internet.
* **Interfaces**  -  Used mainly in the setup of the firewall. In this sense, they meant configuring the interface of each network adapter. Meaning inputting important information needed to make the network adapters function.