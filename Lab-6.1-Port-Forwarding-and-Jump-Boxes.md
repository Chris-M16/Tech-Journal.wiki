## Netplan Configuration
* With our new ubuntu machine (Jump Box) we need to use netplan.
* Refer to my documentation of netplan from Lab 3.1 of SEC 3450, [Netplan](https://github.com/Chris-M16/Tech-Journal/wiki/Lab-3.1-Netplan)

## Port Forwarding and firewall adjustments made to VYOS
### Adjustments prior to Port Forwarding
* Remove the IP route to the DMZ network on RW01. Use 'nm-connection-editor' go to the connection in here and then IPv4 and in the bottom right select IP route and remove the one associated with the DMZ network.
### Port Forwarding
* Create a nat destination rule with the following parameters to port forward any traffic with TCP/80 coming through firewalls eth0 to web01.
![image](https://user-images.githubusercontent.com/71295173/220169716-2d62d051-d5b0-4f20-b101-4e16acc9e746.png)
* All traffic using port 80 or HTTP:// should redirect to the website of WEB01. So browsing to the firewall like HTTP://10.0.17.114 should display your webpage.
### Other Firewall Adjustments
* One of the tasks was to "Adjust the firewall rules from LAN-TO-DMZ  such that mgmt01 can ssh into any server on the DMZ." I already had this set in my firewall settings.
* Another task was to set fw01 to only listen for SSH on the LAN interface (172.16.150.2) and not on all interfaces (0.0.0.0/0).
* To view this run:
```
show service
```
* There should be a line for ssh, run the following to set it and you will need to delete the previous one for 0.0.0.0
```
set service ssh listen-address 172.16.150.2
```
```
del service ssh listen-address 0.0.0.0
```
* Do not forget to commit and save changes.
### Port Forwarding Again (SSH)
* Create a port forward for tcp/22 on the firewall and have it redirected to jump

![image](https://user-images.githubusercontent.com/71295173/220171116-d622c1a8-77dd-4b2f-ab88-d8e800dc44ea.png)

* Adjust WAN-to-DMZ to allow SSH from WAN into jump

![image](https://user-images.githubusercontent.com/71295173/220171177-de0a9d5d-2d45-489c-b6c4-eaf6fcc8033a.png)

* The only adjustment to WAN-to-DMZ was adding the rule above.

## Creating a Passwordless User on Jump
* I referred to a section of my tech journal from SEC 265 for this, it was within the lab process bolded, "[Creating Passwordless Accounts](https://github.com/Chris-M16/Tech-Journal/wiki/Git-and-Linux-SSH-Script)"
* Ignore the part about a script and use your desired username in place of "**sys265**"
* The only other command you may need to run is, "sudo passwd [USER] -d". This will delete the password content if it has any.

## Key based ssh to the jump box
* Create the key pair on RW01
```
ssh-keygen -f [FILENAME]
```
* Use -f to set the filename that the keys are stored in
* We then need to transfer the public key to the jump box.
* I used Chrome Remote to do this. 
    * Sign into MGMT01 via Chrome Remote
    * Open a terminal and ssh onto RW01
    * Locate the public key and copy the contents of it
    * Now SSH onto Jump
    * On Jump create the file, "vi [FILENAME].pub", within the passwordless users .ssh directory, "/home/[USER]/.ssh"
    * Paste the contents of the public key into this new file on Jump.
* Connecting via SSH to the passwordless user 

* https://linuxize.com/post/how-to-use-scp-command-to-securely-transfer-files/
* https://serverok.in/wget-print-content-to-screen



Key based ssh to the jump box
Agent installation on jump
