# Objectives

* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  
* Connect to the new server FS01 from AD02 using RSAT and add File Services.


## Lab Process


*  **Setting Up FS01**

    1. Setup a username and password when prompted.
    2. Use 'sconfig' to set the following parameters: hostname = FS01-firstname, Domain = yourdomain.local, IP = 10.0.5.8/24, Gateway = Gateway’s IP, DNS = DNS Server’s IP.
    3. Now that FS01 is connected to AD02 you should be able to log into your ad domain using the -adm account.



*  **Use RSAT to Manage FS01 via AD02**

    1. On ad go to 'add roles and features'. Hit next until you arrive in the features section. Here you will look for 'Remote Server Administration Tools'. Make sure that box is filled in and then go to the drop down. You should have the 'Role Administration Tools' filled in as well and then go to the drop down of that. You should have the 'AD DS and AD LDS Tools' selected as well. Go down to 'File Service Tools' and select it. In the drop down of File service tools select, 'File Server Resource Manager Tools'. After all that is selected hit next until you can install. 
    2. Next we will want to add FS01 as a server to AD02. To do so right-click on 'all-servers' in server manager. Then click add servers. Select FS01 in here and add it. (it should appear in all servers now along with ad02)
    3. On AD02 you will want to create an OU structure similar to the one we have previously made. The main OU will be called 'SYS255' with sub OU's 'Users', 'Groups', and 'Computers'. In Users add two Users bob and alice. In Groups add a group called Sales-Users. Make Alice a member of Sales-Users.


*  **Use RSAT to add to FS01 and create a Sales Users share**

    1. On AD02 go to the all servers section. Here right click on FS01 and select Add roles and features. Once you get to the roles section open the drop down menu of 'File and Storage Service'. Here select 'File and iSCSI Services' and open this drop down. Here select 'File Server' and 'File Server Resource Manager'. Once that is all selected hit next untill you can install.
    2. On FS01 enter the following, 'netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes'. This will open the firewall to manage the file server.
    3. On AD02 go to File and Storage Services in Server Manager. Then in Servers right click FS01 and select 'File Server Resource Manager'. (This is to ensure that the last step was executed properly. The lab outline has a screenshot of what it should look like if needed.)
    4. In the same directory as the last step go to the shares section instead of servers. Here you will right click and add a new share. Choose the SMB Quick Share option, Choose the fs01 server, and leave the Select by volume options alone. Create a share named Sales and finish.
    5. Next you want to set permissions for this share. To do this you right click and go to the settings. From here you want to add a custom permission. Go to the shares section and remove the "Everyone Access to the share" and add 'Sales-Users' with full control. (to test alice should be able to read and write and bob should not be able to read or write.)



*  **Create a Group Policy to Map the S:\ drive**

    1. To do this you will need to go to the OU you created earlier in the lab. In this OU you will need to create a GPO. Name the GPO whatever you desire(Users-Mapped Drive).
    2. Edit the GPO. Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Maps. Right click this and select New Mapped Drive. Configure the Drive Map with the location as \\FS01-yourname\Sales and change the Drive letter to the S as the lab mentions.
    3. Next go to the common section in the GPO edit. Select Run in logged on users’s security context and select Item-level Targeting. After this click Targeting. Select new item, and since we want the Sales-Users to have access, we will select group. After selecting group make sure to set the group as Sales-Users. Restart and it should be working.


