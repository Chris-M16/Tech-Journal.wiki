# Objectives

*  Get comfortable working with ansible.
*  Use ansible on Windows and Linux.

## Lab Process

*  **Configuring new devices**

    1. With three new devices, controller being ubuntu, and ansible1 & ansible2 being CentOS/Rocky.
    2. Configuring these devices is the same as past labs. For Ubuntu go back to this [lab](https://github.com/Chris-M16/Tech-Journal/wiki/Docker-Lab). Here you will find the first step walks you through the process. We used the IP address of 10.0.5.90 for this device, and we created a named sudo user (your name), and another sudo user named deployer.
    3. Configuring Ansible1 and Ansible2 is the most familiar as we have used cent for over a year now. You can go back to this [lab](https://github.com/Chris-M16/Tech-Journal/wiki/Network-Management) to find centos configuration if need be. Also SYS-255 will have lab information on this as well. As for these ansible1's ip = 10.0.5.91 and ansible2's ip = 10.0.5.92. We only create a sudo user named deployer on these devices. Make sure the password for all deployer accounts is the same.


*  **Installing Ansible and Configuring Keys**

    1. On MGMT we will use PUTTy/PowerShell to SSH into deployer@controller.
    2. On controller to install ansible run, 'sudo apt install ansible sshpass python3-paramiko'. To check this worked run, 'ansible --version'.
    3. On Controller and both ansible devices create the following directory path, '/etc/sudoers.d/sys265'. Note: /etc/sudoers.d/ should already exist. sys265 is not a directory it is a file. The contents of the file should only be one line and look just like this with 8 spaces between each item. 'deployer        ALL=(ALL)        NOPASSWD: ALL'.
    4. In the root directory of Deployer on container create an RSA Keypair. To do so, enter the following three commands, 'ssh-keygen -t rsa -C "SYS265"', 'eval $(ssh-agent)', 'ssh-add -t 14400'. Note: you need to set a password for the key when creating it. Make sure you will remember it.
    5. After this we need to copy this key from container to both ansible devices. From the root directory of deployer on controller enter, 'ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible#-yourname'. Note exchange the # and yourname for proper value.
    6. After this you should be able to ssh with no password into both ansible devices. To do so enter, 'ssh ansible#-yourname'. This will automatically sign you into deployer account with no password needed.


*  **Testing Ansible**

    1. On controller we need to create some new directory structures. Make sure you are doing this in /home/deployer. Here run this command, 'mkdir -p ansible/roles'. This creates the structure we need and then we can go into the ansible directory. Inside the ansible directory we need to create a file called 'inventory.txt' in here on line 1 have 'ansible1-yourname', and on the second line have 'ansible2-yourname'. 
    2. After this you should be able to run, 'ansible all -m ping -i inventory.txt' from your ansible directory. This should output green text and we are looking for ping pong for each device.
    3. We can also run some other ansible commands using this. Like, 'ansible all -a id -i inventory.txt' and 'ansible all -a uptime-i inventory.txt'. Note: use the password for your key, not your account password. Also, if it only runs for one device and then stops re-enter your password even with no prompt. This should then run the command for the next device.


*  **Webmin**

    1. In our inventory.txt file we want to add a line above 'ansible2-yourname'. This line should be, '[webmin]'. This will put ansible2-yourname into the webmin group.
    2. Now we will use ansible galaxy to install the webmin role. In our ansible directory run, 'ansible-galaxy install semuadmin.webmin -p roles/'. You should then be able to see a directory inside of our roles directory called 'semuadmin.webmin'.
    3. In the roles directory create a file called, 'webmin.yml'. The formatting is important so I linked my exact file [here](https://github.com/Chris-M16/Tech-Journal/blob/master/SYS265/controller01/ansible/roles/webmin.yml). Remember use two spaces and do not use tabs.
    4. Also, before this will work we need to edit something in the semuadmin.webmin directory. 
    5. In here go to the tasks directory and edit the webmin.yml file in here. You need to find where it says 'RedHat'. Replace this with 'Rocky'. Now it should work.
    6. To see if it actually works run, 'ansible-playbook -i inventory.txt roles/webmin.yml', from the ansible directory. Should be no red/failed outputs.
    7. We should now also be able to access, 'https://ansible2-yourname.yourname.local:10000'. Here you should sign in with root and root's password. Then you should see some system information.


*  **Getting our own Ansible Galaxy Role**

    1. I opted to get oh-my-zsh. This essentially adds a ridiculous amount of features to our command line and adds some themes.
    2. I followed the default configuration for the file. You can find information on it [here](https://galaxy.ansible.com/gantsign/oh-my-zsh).


*  **Windows Automation**

    1. Run the following three commands to set up openssh. 'Add-WindowsCapability -Online -Name OpenSSH.Server~~!!0.0.1.0'. Then run, 'Start-Service sshd'. Finally run, 'Set-Service -Name sshd -StartupType 'Automatic''.
    2. Now we need to setup our window devices to open with powershell and not cmd. To do so enter, 'Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true'. Follow up by entering, 'New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force'. This should now work.
    3. SSH into both windows devices to store the key on controller. 
    4. Then change our inventory.txt file to contain a new group called windows. In this group have both window devices. Below this create another group called, '[windows:vars]'. Below this have, 'ansible_shell_type=powershell'.
    5. Then we should be able to run, 'ansible windows -i inventory.txt -m win_ping -u chris.mchugh-adm@chris.local --ask-pass'. This should look like the previous ping commands done.
    6. Creating the windows_software.yml file. This should look just like the following [file](https://github.com/Chris-M16/Tech-Journal/blob/master/SYS265/controller01/ansible/roles/windows_software.yml)
    7. Then run, 'ansible-playbook -i inventory.txt roles/windows_software.yml -u chris.mchugh-adm@chris.local --ask-pass'. After this you will have chocolatey installed. If this did not work you can go to each device and uninstall the chocolatey directory and then reinstall manually on each device.


## Issues/Challenging Aspects


* Getting Chocolatey required us to manually install on each windows device which meant we had to uninstall other previous contents.
* Getting webmin to work required us to change the os in the default webmin.yml file.
