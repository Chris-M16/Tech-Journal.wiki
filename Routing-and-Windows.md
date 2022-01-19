# Objectives

*  The goal of this lab is to build a virtual environment similar to the ones we have created in the other corresponding class. The new aspect is that we are using both a Windows Server Desktop and core version. We use these in unison in a new structure of working in the AD.
*  This environment will be used in the remainder of this course and will be built on and most likely rebuilt.

## Lab Process


*  **FW01**

    1. Setup the hard wiring of the FW01 virtual machine. There is only one Network Adapter and there needs to be two. So you will have to click the plus in the top right to add another Network Adapter. Change this new Network Adapter to the LAN adapter.
    2. After the hardwiring is complete boot up the machine and open the window.
    3. After the long boot-up process you want to configure the names of the Network Adapters and then you want to configure the IP address for both adapters. The LAN uses 10.0.5.2/24 as its address and subnet. The WAN uses our custom address mine was 10.0.17.102/24. The other address to know is the upstream gateway which is 10.0.17.2. As for all the prompts regarding DHCP, WAN, IPv6, HTTP just say no to all or skip by hitting enter.
    4. To finish the Firewall setup you need to do it on WKS01. This will be added after the WKS01 section to keep everything in order.


*  **WKS01**

    1. First you want to hardwire the machine by changing the network adapter from WAN to the LAN adapter.
    2. After this you can boot up the machine and log in to the champuser account.
    3. The first thing we want to do is create a new account on the Windows machine and make it an Admin on the device.
    4. After the account is created log out of champuser and log in to the newly created admin account.
    5. Now it's time to configure the IPv4 information. The IP is 10.0.5.100 (does not need to be this), the netmask is 255.255.255.0, the gateway and DNS are both 10.0.5.2 for now.
    6. The only remaining step for this section is to change the hostname to wks01-yourname and then reboot the device.


*  **PfSense** (Finishing Firewall Setup)

    1. On WKS01 open a web browser and go to 10.0.5.2. Login using the default credentials.
    2. All the information you need to enter throughout all of the setup pages is the hostname as fw01-yourname, domain yourname.local, primary DNS server 8.8.8.8, and uncheck the 'block RFC1918 Private Networks'. The only other thing is to set the password at the end.
    3. After this WKS01 should now be able to access the internet and should be able to ping google.com.


*  **AD01**

    1. Of course the first step is to set up hardwiring by switching from WAN to LAN.
    2. Then enter the command 'sconfig'. This will allow us to change all the information we need.
    3. First select prompt 8 (Network Settings) and then follow prompts to change the IP to 10.0.5.5, then set netmask to 255.255.255.0, and set the gateway to 10.0.5.2. After this go to the prompt to set the Preferred DNS and set it to 10.0.5.2.
    4. After this you are meant to change the Window Update Settings (option 5) to Manual.
    5. Lastly change the computer name (option 2) to ad01-yourname. Then restart the device.
    6. You should be able to ping stuff after this.

***

*  **Installing AD on Server Core**


    1. Enter 'powershell' into the command line to enter powershell.
    2. Then to install Active Directory enter 'Install-WindowsFeature AD-Domain-Services -IncludeManagementTools'
    3. After this to install and set up a new forest enter 'Install-ADDSForest -DomainName yourname.local'
    4. After the reboot and the long setup period enter whoami in the prompt and it should display 'yourname/administrator'.

*  **Joining WKS01 to Domain**

    1. This step can be performed via Powershell. However, I am more comfortable doing so on WKS via GUI. To do so go to about your PC and here there will be a little hyperlink in the top right. Click that and it will direct you where you need to be.
    2. You will want to click the change hostname/information. Then when this appears at the bottom of the window you will see 'workgroup' selected. Select 'domain' and in there enter 'yourname'. Then enter Administrator as the username and enter the password you set on the AD01 machine. After this, you should be added to the domain.


*  **MGMT01**

    1. Once again set up the hardwiring by changing the adapter to LAN.
    2. Then boot up and log in. After this open cmd and use sconfig to set up all the network information. Set the IP to 10.0.5.10, the gateway to 10.0.5.2, and the DNS to 10.0.5.5.
    3. You then want to change updates to manual and change the hostname just as before.
    4. After the reboot join the device to the domain by using sconfig. After this reboot log in using the domain account not any local account. This can be done by adding @'yourname' to sign in to the admin account on the domain.


***

*  **Working in AD GUI**

    
    1. Click tools and add features and roles. Then click next until you get to features. Select Remote Server Administrator Tools, Role Administration Tools, AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, and File Service Tools. Then keep hitting next until you can install them.
    2. After all that has been installed access Active Directory Users and Computers. In here go to the users folder and create two new users one that is an admin account that will be joined to the 'Domain Admins' group, and the other as a regular user.
    3. After those accounts are created go back to the Server Manager go to the DNS tab and open DNS Manager. Here you will want to create an A record for fw01-yourname. Then go to the reverse lookup zone and create a zone for 10.0.5. In here manually create PTR records for ad and mgmt. The others can be added by updating the associated PTR records via the A records.

*  **Deliverable Process**

    1. The deliverables are quite straightforward aside from deliverable 5 in which we had to figure out how to display a list of the PTR records. We were shown how to do so for the A records which was by entering 'Get-DnsServerResourceRecord -ZoneName yourname.local -ComputerName ad01-yourname -RRType A' into Powershell.
    2. My first thought was to change the RRType to PTR. This displayed nothing. So I then tried to remove arguments from the command so I could see a big list of the records in this area. This proved there was no PTR records here.
    3. Upon doing some research I found out you can enter 'Get-DnsServerZone -ComputerName ad01-yourname' and it would list all the possible zones. Here I saw the zone we used before which was 'yourname.local' and I also noticed that there was a zone named after our reverse lookup zone called ‘5.0.10.in-addr.arpa’. So I used this as the zone in the previous command we used for A records and changed the RRType to PTR. This displayed everything perfectly.


## Errors/Issues With Lab Process

My biggest issue in this lab was after my first attempt. I ran into a completely new issue which was URL's would not work and I was not able to ping domain names outside of my domain like google.com or champlain.edu. However, I could ping IP addresses outside of my domain. I went through all my devices and none of them could do it properly aside from the firewall. I then tried to edit the DNS server back to the firewall on wks so that I could test that and it still did not work. So I then thought something was wrong with the firewall and I could not find anything wrong. After monkeying around with a bunch of things I tried to take a bunch of steps backward and eventually realized I was bound to create more of a mess than anything. So I reverted all my machines back to the snapshot created when they were brand new. I redid the whole lab and everything worked.

My only assumption for what could have gone wrong is somewhere in ad and mgmt I did something wrong. This is the newest part to me having the intertwined and seeing how the information is different for each user in the server manager might have tripped me up. So switching between users and installing things and setting them up in the correct places and order.


## Terms/Topics to Learn About



1. Not being able to resolve DNS names outside of the network but IP addresses working.
2. Working with server core and server desktop intertwined (mainly just the thought of an active directory inside another)
3. Also getting more comfortable with joining domains via PowerShell and figuring out what else would go into that.