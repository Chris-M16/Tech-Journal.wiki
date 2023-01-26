## Introduction

* The goals of this lab were to dive deeper into the functionality of Nmap and learn new parameters, and on top of this setup remmina on Kali to RDP onto a Windows 10 machine.

## Initial Win10 Connectivity

* After turning the Win10 machine on we were able to send a ping from Win10 to Kali but not the other way around.
* We were able to use nmap from kali to Win10 to establish a connection. This initiated an ARP request for the IP of the Win10 device. The Nmap command run was, 'sudo nmap 10.0.17.45 -p 9999'.

## RDP

* Enable RDP on the Win10 machine by any means (add user if not already added)
* Test RDP is up by running a nmap scan as follows, 'sudo nmap 10.0.17.45 -p 3389'
* This should show the port as open as this is the port used for RDP

## Remmina

* In my case Remmina was not installed on my Kali instance.
* To install Remmina do the following: updated your package manager, 'sudo apt-get update', then install the package as follows, 'sudo apt-get -y install remmina'.
* After this the Remmina software should be installed and accessible
* Open the application and click the button in the top left to add a new connection.
* Fill out the appropriate information (Name, Group, IP, username, password)
* When first connecting you need to accept the certificate when prompted by pressing 'Yes'.

## Nmap options/parameters

* To build on the previous Nmap command we ran to display the RDP port was open we can add -sV parameter which is  mainly important for showing the version field. (Syntax, 'sudo nmap -sV 10.0.17.45 -p 3389')
* To get the most information we can use the -A parameter which will provide us with information like OS detection, version detection, script scanning, and traceroute. (Syntax, 'sudo nmap -A 10.0.17.45 -p 3389') 
* IMPORTANT NOTE ON -A: The information is not always accurate. In fact this lab showed that the OS was Windows XP but it is actually Windows 10
* Scanning range of ports, 'sudo nmap 10.0.17.45 -p 1-6000'
* Scanning list of ports, 'sudo nmap -A 10.0.17.45 -p 135,139,445,3389'

## Extra Win10 Information

* A step in the lab was to turn on network discovery and file and printer sharing in the Advanced Sharing settings. Turn these on in both the Private and Guest or Public tabs.

## Reflection

* Note: when trying to view ARP packets and other packets from the same devices in Wireshark filter for **ethernet** as ARP does not contain the IP address in the IP field.
* Enable Network discovery and file and printer sharing on both Private and Guest or Public.
* Overall this lab was quite smooth. The only few things to really take note of are mentioned above. It is fascinating how much information we are able to get from one host with one port by using nmap -A.