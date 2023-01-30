## Introduction

* Wazuh is an open-source ELK-based SIEM. It will allow us to get more details on our logs and in general, it will allow for more centralization of logs.
* The goal across labs 3.1 and 3.2 was to configure our network to be prepared for this implementation.

## Network Modifications

* Disabled Syslog logging to the Syslog server from FW01 and web01.

## New Machines

* **WKS01** - Windows machine on LAN interface
* **FW-MGMT** - vyos firewall machine to separate MGMT network from LAN network.
* **MGMT02** - Windows Server on the MGMT network 
* **Wazuh** - Ubuntu server on MGMT network used as our single node for logging ingest (Wazuh Server)

# Relevant Configuration

## FW-MGMT

* Hardwiring Network adapter 1 = LAN, Network Adapter 2 = MGMT. 
* Eth0 = LAN-172.16.150.3/24, ETH1 = MGMT-172.16.200.2/28
* Gateway and DNS = 172.16.150.2

## MGMT02

* IP Address: 172.16.200.11, Netmask: 255.255.255.240, Gateway: 172.16.200.2, DNS: 172.16.200.2

## RIP on FW1 and FW-MGMT

### FW01
```
set protocols rip interface eth2
#share routes to the DMZ
set protocols rip network 172.16.50.0/29
```
### FW-MGMT
```
set protocols rip interface eth0
#share routes to the management network
set protocols rip network '172.16.200.0/28'
```
### FW01 NAT for MGMT
```
set nat source rule 20 description 'NAT FROM MGMT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.200.0/28'
set nat source rule 20 translation address 'masquerade'
```
### FW-MGMT DNS Forwarding
```
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.200.2'
set service dns forwarding system
```

# Wazuh

## Initial Configuration

* Hardwiring - MGMT network
* IP configuration via [Netplan](https://github.com/Chris-M16/Tech-Journal/wiki/Lab-3.1-Netplan) - IP: 172.16.200.10/28, Gateway: 172.16.200.2,DNS: 172.16.200.2. (Attached Netplan link shows exact config used in last image)

## Wazuh Server

* On the new Wazuh machine (or via SSH) run the following command to install wazuh (this takes quite some time to fully download and start):
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
* After installation it will output the default username - wazuh and a password which is unique after installation. (If you forget the password the following is documentation on [Password Management](https://documentation.wazuh.com/current/user-manual/user-administration/password-management.html) where you can change the password or get a new one generated)

## Agent Setup

* Browse to the Wazuh server in a web browser and log in with the credentials given above. Go to the Agents tab
* In the agents tab we will deploy a new agent with the following config: Redhat/CentoS, CentOS 6 or higher (Note, it will work on rocky 8), x86_64, 172.16.200.10, linux.
* After these were all selected and inputted we can copy the command generated and then run that on WEB01 to deploy our agent on it.
* Say yes to the installation prompt, and enable and start the wazuh service.
* After this we should be able to see one agent deployed on our wazuh server via the web browser.

## Agent Directory Strucure

* From my research the files for wazuh agents are stored in **'/var/ossec/etc'**. ossec.conf contains the configuration for wazuh making it the most important
* The below image shows the directory structure on WEB01
![image](https://user-images.githubusercontent.com/71295173/215550010-d58c0bc6-341b-484e-83d0-c7e9605f0db2.png)
