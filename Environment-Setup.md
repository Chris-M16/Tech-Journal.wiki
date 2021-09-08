In this first lab, we set up our virtual environment. This environment will be used a lot in the course of this semester.

The goals of the lab are below:
* Become familiar with your lab environment
* Configure your own firewall that separates your student local area network from the other students in the class (SYS255-WAN)
* Configure a single Windows 10 Workstation to communicate with the Internet


*  **Firewall Setup**
    1. C**onfiguring the network adapters** in vcenter. This was done by right-clicking on the firewall and going to settings. From here we had to change the second adapter from the default WAN to our custom LAN.
    2. **Assigning interfaces**. Before performing any tasks we double-checked that the MAC addresses matched up to confirm we had the adapter's set up correctly. Assigning the IP addresses to these interfaces is a bit tricky. The WAN setup only required us to fill out these fields: subnet mask, upstream gateway, IPv4 name server, and obviously the IPv4 address. The rest of the prompts are either answered with n (for no) or by pressing enter to skip. As for the LAN setup, we input the IPv4 address and the subnet mask. Once again, the rest of the prompts are either answered with n (for no) or by pressing enter to skip.


*  **Windows Workstation Setup**