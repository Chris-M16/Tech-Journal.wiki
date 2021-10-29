## Server Roles and Features

* You will need to add all DHCP Server Roles to FS01. 
* You will also need to install DHCP features and Remote Management Features to both FS01 and **AD02**

## Configuring DHCP

I initially did not install DHCP features for AD02 so the GUI was not working. So I will have a section for what I did in the CMD of FS01 as well as what I did in the GUI on AD02.

### CMD Configuration

* The first realization I had at this point was that **netsh dhcp** was the command that was going to get me where I needed to be. After some command entering, I figured out the next step.
* The next step I did was create a DHCP scope. This was done by entering **netsh dhcp add scope 10.0.5.0 255.255.255.0 02**. The first address is the scope for IP addresses, the second is the subnet mask, and the third value (02) is just me naming the DHCP scope(this could have been anything).
* After that, I eventually entered a command that led me to the right spot. This was **netsh dhcp server scope 10.0.5.0**
* From there I could add all the features I needed. The next thing I added was the IP range. This was done by entering, **netsh dhcp server scope 10.0.5.0 add iprange 10.0.5.150 10.0.5.175**
* The remainder I realized I needed to use, **netsh dhcp server scope 10.0.5.0 set optionvalue**
* This next step was me adding the default gateway. This was done by entering, **netsh dhcp server scope 10.0.5.0 set optionvalue 003 ipaddress 10.0.5.2**. The 003 is the optionvalue I wanted to set which is the default gateway. I found this from a website that had all the optionvalues listed out for DHCP. You then have to put what type of data you are entering which was an IP address, and the IP address is what followed this.
* To set the domain I used the same premise as before. The command was, **netsh dhcp server scope 10.0.5.0 set optionvalue 015 string chris.local**


This was when I realized that I could do it way easier from the GUI and with the help of others I realized what feature I was missing.

### GUI configuration

* Setting up DHCP in the GUI is quite easy. As I saw others do it and it just required you to enter the addresses into the proper fields. Then you eventually add scope options.
* I had already created the basis for DHCP through CMD, including two scope options.
* The only thing I added in the GUI was the DNS servers. This is done by selecting configure options in the scope options folder. Then finding DNS servers and enter the accurate information.
* I double-checked that the stuff I entered from the CMD was correct and it was exactly what I would have got if I had entered it from the GUI.

### Other Aspects

After all that my DHCP was set up properly. All that was left was to setup WKS02 to it. This was quite simple as we have done this several times prior. I just got rid of the old DHCP address (even though there was nothing there) and then tried to renew it. Since it was all hooked up through DNS it allowed for this to work. 