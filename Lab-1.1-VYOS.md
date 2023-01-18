## Initial Setup (HardWiring)

* To setup the machine in this lab we needed three network adapters. This requires us to add another network adapter as by default there is only two.
* To add a new adapter to the machine enter the settings page and click add a new device in the top right. Select a network adapter.
* For this lab our first network adapter used our WAN network, our second used the DMZ network, and the third uses the LAN network.
* After this power on the device and open the web browser.

## Setting the Hostname

* The basic approach for changing settings is configure, command, commit, save, exit.
* To set the hostname the command is, 'set system host-name fw1-chris'. Where fw1-chris is the desired hostname of the machine.
* So run configure, then run the hostname command, then commit, then save, and then exit. 
* To show that the hostname is updated you need to exit to the login page and then login again.

## Configuring Interfaces

* To check the interfaces run, 'show interfaces'
* This needs to be done before assigning IP's as some of the interfaces may be using DHCP.
* If they are using DHCP then enter configure and run, 'delete interfaces ethernet eth# address dhcp' where # is the eth #(0,1,2...). Commit and then save these changes.
* It is important to add descriptions to interfaces so that you can remember what that interface is for and check for any mistakes.
* To add a description, configure, then run 'set interfaces ethernet eth# description _DESCRIPTION_', commit, save. Repeat for all interfaces
* To set the IP address of the interfaces run, 'set interfaces ethernet eth# address _IPADDRESS/MASK_'. commit and save, repeat for all interfaces.
* Confirm that this is all set properly by running, 'show interfaces'

## Gateway and DNS

* Set both the default gateway and DNS server to the SEC350-Gateway Firewall at 10.0.17.2.
* To set the default gateway run the following, 'configure' and then 'set protocols static route 0.0.0.0/0 next-hop 10.0.17.2'
* To set the DNS server run, 'set system name-server 10.0.17.2'
* commit and save
* To test that everything is set up properly you should be able to ping google.com.

## NAT and DNS Forwarding

* NAT forwarding allows for other machines going through the firewall using a different network to ping using IP addresses
* To configure this run the following, 'configure'
* set nat source rule 10 description "NAT FROM DMZ to WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 172.16.50.0/29
* set nat source rule 10 translation address masquerade
* commit and save
* To confirm these configurations run, 'show nat source rule 10'
* DNS forwarding allows these other machines to ping using domain names.
* To configure this run the following, 'configure'
* set service DNS forwarding listen-address 172.16.50.2
* set service DNS forwarding allow-from 172.16.50.0/29
* set service DNS forwarding system
* commit and save
* Confirm this worked by pinging google.com or some other domain from one of those machines on the network you forwarded.

