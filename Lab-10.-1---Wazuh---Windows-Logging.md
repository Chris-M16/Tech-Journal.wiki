## Active Directory Domain Serice Setup MGMT02
* I referred to my old documentation on setting this up [here](https://github.com/Chris-M16/Tech-Journal/wiki/DNS---ADDS-Role).
* The basic steps are as follows:
    * Install ADDS
    * Promote to Domain Server and create new forest
## FW-MGMT Configuration to Allow Domain Joining
* Create a new firewall rule on LAN-to-MGMT that accepts the following destination ports: 88,135,139,389,445,53,389,49152-65535. You also need to specify the protocol as tcp_udp.
* This will allow for WKS01 to join the domain now.
## WKS01 Joining the Domain
* Set the DNS server on WKS01 to the IP of MGMT02 (172.16.200.11). You can set the backup to the default gateway of your device to be safe.
* Then change the Workstation to use Domain chris.local instead of workgroup. Once this is set you will need to provide credentials to the domain and if successful you will need to restart the machine.
* Once restarted you can login to the domain accounts.

## Wazuh Deployment
* To deploy a new wazuh agent we need to access the wazuh dashboard and go to deploy new agent.
* In this page we will select windows and specify the IP of the wazuh server (172.16.200.10). You also want to specify the group which we set to windows. We had to create this group which is easy. To create a group access management and groups then in here you can create a new one.
* Once you have all the options selected to deploy the agent you can either try to copy/paste it to the desired machine or scp or any other form of getting the command to the machine. 
* You need to run this command in a Administrator Powershell on WKS01.
* After it finishes running you need to run the following to start it, **NET START WazuhSvc**
* If this starts successfully it should appear in the Wazuh Agents dashboard.
### MGMT02 Wazuh Deployment
* I opted to type the command out for MGMT02 as it was the most direct approach to getting the command on the machine.
* However, we cannot invoke web requests on mgmt02 due to our firewall. Therefore I had to make a temporary rule to install the Wazuh agent on mgmt02.
* The rule I used was 999 on MGMT-to-LAN and it allowed access from source address 172.16.200.11 to anything. As soon as the download of Wazuh was finished I deleted this rule and updated my firewall.
* Once again you need to start the Wazuh agent, **NET START WazuhSvc**
