## Configuration

* The following block of code shows a generic format for netplan conf files:

```
network:
    version: 2
    renderer: NetworkManager
    ethernets:
        enp1s0:
            dhcp4: false
            addresses:
                - 192.168.122.250/24
            nameservers:
                addresses:
                    - 192.168.122.1
            gateway4: 192.168.122.1
```
* The image below is the config of Wazuh in our lab environment.

![image](https://user-images.githubusercontent.com/71295173/215541378-183dc5ba-3fb9-42b2-bdd3-564c3603058f.png)

* After editing the file in /etc/netplan/ to match these configurations you apply these network changes by running, **'sudo netplan apply'**
