# Objectives

*  Configure SNMP on fw01, web01, and ad01. 
*  Configure a network monitoring system on a new device nmon01.

## Lab Process

*  **Prelab Setup WEB01**

    1. Hardwire to LAN. Change address to 10.0.5.200/24. Change hostname. Setup Records. Join Domain. Create named sudo user.


*  **Configure SNMP Services on FW01**

    1. In a web browser on WKS01 go to your firewall's IP address (10.0.5.2) and log in using the pfsense credentials you have set up.
    2. In pfsense open the drop-down menu for Services and you should find SNMP in that list. Select this.
    3. In this you will want to enter the following, Check the box to Enable the SNMP Daemon, leave polling port at 161, set system location to Lakeside, set system contact to your name, set Read Community String to SYS265, the only other change is at the bottom and you will want to select the Bind Interface to be LAN.
    4. After all that is set up scroll back up to the top of the page and you should see a little refresh button on the right side of the screen. Press this to restart the SNMP service.


*  **Configure nmon01**

    1. Once again this is quite similar to past setups and only varies a bit because it is Linux and not windows. The information to do this starts with changing the hardwire to LAN, change the address to 10.0.5.11/24, set DNS's IP, add the domain to the search, change the hostname, create records and join the device to the domain, create a sudo named user, disable root ssh, and then access this device via ssh from mgmt01.


*  **Installing and Testing SNMP on nmon01**

    1. Everything in this section will be performed via SSH to nmon from mgmt. Run 'sudo yum install net-snmp-utils' this will install SNMP services.
    2. To check that it worked run 'snmpwalk -Os -c SYS265 -v2c  fw01-yourname system'


*  **Install SNMPD on web01**

    1. Once again you will be using ssh to do this. You will run this command to install it 'sudo yum install net-snmp-utils net-snmp'
    2. We need to change the snmp conf. file. Before we do this we want to make a backup of the original just in case. Then we will change the real snmp conf file to contain the specific four lines. Line 1 'com2sec myNetwork 10.0.5.0/24 SYS265' Line 2 'group myROGroup v2c myNetwork' Line 3 'view all included .1 80' and Line 4 'access myROGroup "" any noauth exact all none none'. Make sure to save this file.
    3. After this you want to enable and start the SNMPD service. Confirm the service is running.
    4. Now we want to allow port 161/udp through the firewall and make sure to restart the firewall. 
    5. To make sure everything is good switch to ssh to nmon. Here run 'snmpwalk -Os -c SYS265 -v2c web01-chris system'. The output should look somewhat similar to the previous test.


*  **Installing SNMP Services/Tools on AD01 and MGMT01**


    1. On mgmt01 you can install SNMP services for ad01. Do this and confirm it was successfully installed.
    2. On mgmt01 install SNMP-tools remote administration feature and install this for mgmt01.


*  **Enabling Remote Management for AD01 on MGMT01**

    1. To start on MGMT01 you will want to invoke powershell on AD01 remotely. Then enter 'Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True'. This one command should allow you to use remote management for AD01 now.
    2. Now that you can do this go to remote management and then services under services and applications. Look for SNMP in here and you will want to set the community string to 'SYS265' and set it to Read-Only.  Then get rid of the local host query and add one for 'nmon01-yourname'. There should only be those two things entered in either field. 


*  **Capturing SNMP packets nmon01->web01**

    1. To do this you need to run commands on both devices. First run 'sudo tcpdump -i ens192 port 161  -c10 -AAA' on web01. This will now be listening.
    2. Now you want to go to nmon01 and run this command 'snmpwalk -Os -c SYS265 -v2c web01-yourname system'. After running this you should now be able to see an output on web01 and you should be able to find the community string 'SYS265'


***


## SNMP

* SNMP stands for 'Simple Network Management Protocol'
* SNMP is a protocol that lies on the Application Layer of the TCP/IP model.
* The job of SNMP is to gather information regarding the activity of network devices. This information can be bytes, packets, packets transmitted, the connection speed between devices, and the number of connections a web server receives.
* The way SNMP works is by sending messages, referred to as PDU's (protocol data units), to other devices on the network that will respond to these. These messages can be used to capture any data that the network administrator desires.

Source: [https://www.helpsystems.com/resources/articles/snmp-basics-what-it-and-how-it-works](https://www.helpsystems.com/resources/articles/snmp-basics-what-it-and-how-it-works)

## Terms/Topics that were unfamiliar


1. SNMP
2. OpenSource Monitoring