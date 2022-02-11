# Objectives

*  

## Lab Process

*  **Configure Docker**

    1. Like usual start off with changing the Network Adapter to the LAN.
    2. We then want to set all the usual network configurations. This is different on ubuntu as we do not have nmtui.
    3. We have to use an editing tool to edit this specific config file, '/etc/netplan/00-installer-config.yaml'. (formating is weird so follow the process of this source, [Configure Network on Ubuntu](https://vitux.com/how-to-configure-networking-with-netplan-on-ubuntu/))
    * A few notes, 
        1. Do not capitalize any of the words.
        2. Include both the IP of your DNS server and your search domain under the nameservers section. (10.0.5.2, name.local)
        3. Where it says DEVICE_NAME you want to delete that and enter the name of the ethernet (you can find this in 'ip a' look for the cable that has your DHCP address, it should be ens followed by some number.)
        4. Also you do not want it to be titled 'gateway' you want it to be 'gateway4'.
    4. To apply these changes enter 'sudo netplan try' (this will test that the configuration is viable). After this enter 'sudo netplan apply' (this applies the changes).
    5. I could not figure out how to restart the specific service so I just restarted all systemctl services. 


*  ****

    1. 


*  ****

    1. 


*  ****

    1. 


*  ****

    1. 


*  ****


    1. 


*  ****

    1.  


*  ****

    1. 


***


## Docker

* 



## Issues/Challenging Aspects


1. 