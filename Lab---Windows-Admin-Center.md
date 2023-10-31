## Installing Windows Admin Center
* On FS01 install Windows Admin Center from the following link, https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/plan/installation-options, there are several installation types.
* In our case, the installation type we needed was Managed Server. Install this run it and follow the prompts.
* Once installed and opened, you browse to https://fs01.mchugh.local to access WAC.
* On the main page you need to press the +Add button and then add AD01.
* You cannot add WKS1 until you run the following command in an Elevated Powershell and follow the prompts:
```
winrm quickconfig
```
* If this goes well you should now be able to add WKS1 on WAC. Remember to use the domain MCHUGH\
## Adding Extensions to WAC
* Click on the Extensions option in WAC, click the extension you want to add, and click Install.
* We installed Active Domain and DNS

## Using Remote Powershell
* Connect to the device on the WAC interface with domain credentials.
* Look for the Powershell option in the left-hand column and select it
* Provide proper domain credentials and you should have access to run remote commands.

## Using Remote Desktop in WAC
* Before you can connect to a machine using Remote Desktop you need to enable it on the Windows 10 machine. The following outlines how:
    * Go to System and Security in the Control Panel
    * Click Allow Remote Access
    * Change the setting to Allow Remote Access
* In WAC, Connect to a Windows 10 machine that has Remote Desktop enabled and use domain credentials like ex: MCHUGH\chris.
* In the left-hand column select Remote Desktop.
* Enter proper Domain Credentials and you should have access. 