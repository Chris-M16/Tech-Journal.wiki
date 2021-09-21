# Lab Introduction

The goal of this lab was to get some experience in Linux as well as set up our DHCP server. We used a prebuilt version of CentOS which is a distro of Linux.

## Lab Process


*  **Networking**

    Just like the past labs the first step when setting up a new server is to network it. This is done in vcenter. All you need to do is switch the network adapter from WAN to your custom LAN adapter.


*  **Configuring Network Settings**

    This step could have been done in the config file. However, I found it easier to do in nmtui so the steps below are based on nmtui.


    1. The first step is to check your network settings by entering **ifconfig**. In this, you should see two separate fields. The first is the one that we will be modifying.
    2. Next enter **nmtui** and select edit a connection. Choose the field mentioned before (ens192).
    3. Use the arrow keys to navigate to the right side and select edit.
    4. Using the arrow keys go to IPv4 configuration where it says <automatic>. Select this and change to <Manual>. Afterward select show.
    5. Now enter the following fields: IP address including CIDR notation (xxx.x.x.x/24), gateway, DNS server, and the search domain. After this go to the bottom and select ok. Now that you are back to the previous page go to the bottom and select back.
    6. To change the hostname go to "set system hostname". Select this and then enter in the desired hostname and select ok. 
    7. After this you can quit out of nmtui.
    8. To check that you set it up right you can enter ifconfig in the command line and the first field should contain the information you just entered into the nmtui GUI (aside from the hostname).
    9. One last important step is to enter **systemctl restart network**. This will restart the network and this will actually allow for it to properly work.


*  **Working with Users**

    1. To create a new user use the command **useradd**. Example:"useradd chris". Then to change the password of this account use **passwd**. This works by entering passwd followed by the username. Enter the password in the new field that appeared, and make sure to enter it accurately as you will not see what you are inputting. 
    2. To add users to groups use the **usermod** command. The way we used this command was "usermod -aG 'group' 'username'. The group in this case was wheel. You can now sign in to the device using this user.
    3. When you sign into the device using this user you will have to log in to sudo. To do so all you need to do is enter "sudo -i". It will then ask for the password. After you do this you can perform commands you otherwise would not have been able to.


*  **Finalizing Setup**

    1. You need to configure the reverse and forward lookup files in the active directory for DHCP. (past lab has steps to do so)

# Reflection

### New Commands (new ones from lab + three I found on my own)

### Important! Use man 'command' to learn about any command.

* **ifconfig** - shows layout of network interface
* **nmtui** - a nice GUI to enter network configuration into.
* **systemctl restart** - <systemctl restart 'field'> - This was used to restart network after setup
* **useradd** - <useradd 'username'> - adds a new user
* **passwd** - <passwd 'username'> - allows you to change the password of a user
* **usermod** - <usermod -aG 'group' 'username' - so far have used to modify users group
* **pwd** - Show the present working directory
* **history** - lists history of commands

Commands I found

* **grep** - grep is the control f of Linux. It allows you to search in files for certain strings.
* **fold** - This is useful when writing long lines of code. It allows you to set a character limit per line. When that limit is hit it will move to a new line.
* **ac** - ac stands for accounting.It shows the connect time statistics for all system users as read from the /var/log/wtmp file. It is often used when the sysadmin wants do log the user's connectivity time.

### Tricky Aspects

Not much was tricky this lab. However, I did get caught up when it came to using ssh to connect to my dhcp server. This was because I was trying to do so in powershell ISE and you cannot do so. Powershell ISE is meant to be a coding enviornment. You need to do this is the normal powershell.
