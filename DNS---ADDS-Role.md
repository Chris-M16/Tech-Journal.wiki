# Lab Introduction

In this lab, we began to work in Windows Server. Here we worked with DNS(Domain Name Server) and ADDS(Active Directory Domain Services).

## Lab Process


*  **Server 2019**

    1. **Configuring the network adapter** in vcenter. This was done by right-clicking on the ad01 VM and going to settings. From here we had to change the adapter from the default WAN to our custom LAN. This is the same process as the previous lab with the firewall and the workstation.
    2. **Setup**. We went with all the default settings for the setup. The only thing we modified was the administrator password.


*  **Host and Network Configuration**

    1. **Server Manager**. This opens up with the startup of the device. If for some reason it does not you can search for it on the device. This allows for us to configure things more conveniently.
    2. **Configuration**. From this interface, we configured our IPv4 properties. One important thing to note is that after doing this you may be prompted by windows asking if you want this device to be discoverable by other devices on the network, and you want to say **YES** to this. We also changed the timezone and the name of the device.
    3. **Testing Connection**. To confirm that we imputed the right information for IPv4 we tested if we could ping google.com.


*  **Working with ADDS**

    1. First we need to **install ADDS** in our server manager. This is done by clicking on manage in the upper right corner. From here you select Add roles and features. Press next until you see a list of boxes that can be selected. Look for Active Directory Domain Services and check that box. Add the features and then press next until you can install them. 
    2. **Promotion**. After this has been installed a popup should appear. In this, you need to select "Promote this to a Domain Server". After this create a new forest called "firstname.local", and then you will enter the password for this.


*  **Working with DNS**

    1. After the restart from the ADDS set up your DNS server in your IPv4 configuration should have changed to 127.0.0.1. This is just a loopback. Meaning it points back to itself and anything that is not handled here will be directed to the firewall.
    2. **Adding a DNS Record.** 
        1. **Forward Lookup Zone.** To access this we right-click in the DNS section of server management and click on DNS manager. In here we click on our device name and go to forward lookup. Then we go to our name.local in here and right-click to create a new host(A or AAA). We only did this for the firewall as the active directory already had one.
        2. **Reverse DNS.** This is in the same window we were just in. Just right-click on Reverse Lookup in the drop-down menu on the left. Then create a New Zone. Use all the defaults aside from adding the address. The address of this new zone was 10.0.5.X(x does not get filled in). After this, we go back to the forward lookup zone and go into both the firewall and active directory files and uncheck and check the Update/Create a PTR record, and then hit apply. After this go back to your device name on the left side and at the top click on the refresh directory icon. Then in the Reverse lookup folder, there is a folder. In this, you will find a reverse lookup file for each the firewall and the active directory.


* **Creating New Users in AD DS**

    1. Right-click in the AD DS window of Windows Server Manager. Then click Active Directory Users and Computers. From here direct yourself to the user's folder. 
    2. To add a new user right click and go to new and then click user. For this lab, we added two users, one admin account and one normal. The difference was the inclusion of (adm) in the admin accounts name to differentiate and also adding this user to a group.
    3. Adding users to groups. To do so you right-click on the user and click add to a group. From here you go to the blank box. Here you enter the name of the group, and you can conveniently press check names to figure out if it is a real group.


* **Adding Our Workstation to the Domain**

    1. The first step is to change the DNS server in the IPv4 configuration. In this lab, we changed it from 10.0.5.2 to 10.0.5.5.
    2. On your workstation. Go to the same window where you change your device's name. Here you will want to click change. Then you can leave the computer name as we have already changed it. What will be changed is at the bottom. Instead of having Workgroup selected. You want to select Domain. In this field, you enter the name of your Domain. Then you will be prompted with a window asking for name and password. Use the admin account information for this. After this restart and it will be set up.
    3. You can now log in with the domain on the workstation. This can be done by entering firstname.lastname@local and then the password. The username is set up this way as that's how the lab instructed us. This name could be different.

# Reflection

### Tricky Aspects

*   For whatever reason I had a painful time getting through the "Adding your workstation to the Domain part". For some reason, I could not ping my domain from my workstation. I tried to go back through the lab step by step at least five different times in total. In class, I also tried to get help from people who are more familiar with this environment. Even they could not figure out what the issue was. 

    After a day of not working on it and coming back, I eventually got it to work. This was not until I had tried every troubleshooting approach out there. Some of these approaches I worried would have seriously messed up my whole environment. However, it worked out in the end.

    Since I tried so much I can not say exactly what it was that fixed this issue. However, the last few steps I went through I do recall. These could have been messed up from previous attempts. However, what I noticed when going through the final steps of the lab this final time was that I was only getting the firewall address and name back from a nslookup. The active directory was nowhere to be seen and I was getting a message saying something was wrong. I thought to myself, " If I cannot get the active directory to appear then I must be missing this connection." Sure enough, I went into the IPv4 configuration on the workstation and the DNS server had changed back to 10.0.5.5. I know this was a step in the lab, and believe me I changed this at least three different times. However, after this final time it all worked. Therefore, it is hard to say exactly what caused this aching troubleshooting process.

### Terms

* **Windows Server**  -  This is similar to Windows 7,8, or 10 in the sense that it is an Operating system. It costs more and allows you to do more. This is not a server hosted by Windows. Rather an advanced Windows Operating System.
* **Active Directory**  -  This is a system made by Microsoft for Windows. Essentially it is to aid the process of organization for companies.
* **ADDS**  -  Active Directory Domain Services  -  This is a server role in the Active Directory. It allows admins to work with information, network resources, and more.