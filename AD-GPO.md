# Objectives

*  Setup GPO
*  Deploy Application

## Lab Process

*  **Prepare an OU via GUI**

    1. On MGMT in Active Directory and Computers create a new OU called, 'Test OU' inside of your domain. 
    2. After this has been created move wks01-yourname and your default named user into this OU.


*  **Working with OU's in Powershell**

    1. From PowerShell via AD we will create a new OU called 'Software Deploy'. To do so enter, '_New-ADOrganizationalUnit -Name “Software Deploy” -Path “DC=chris,DC=local”_'. You should now be able to check that this appears with the other OU's after refreshing.
    2. After this we need to move WKS01 and your default user account into the directory. To do so enter the following, '_Move-ADObject -Identity “CN=**file**,OU=Test OU,DC=chris,DC=local” -TargetPath “OU=Software Deploy,DC=chris,DC=local”_'. Where it says '**file**' is where you will enter the name of your WKS01 and the name of your default named user. Only do one at a time. EX. 'CN=WKS01-chris,OU...'
    3. Now that the files have been moved from the Test OU to Software Deploy we can remove Test OU. To do so we first need to disable its protection from being deleted. To do this run the following, '_Set-ADOrganizationalUnit -Identity “OU=Test OU,DC=chris,DC=local” -ProtectionFromAccidentalDeletion $false_'.
    4. Now that the protection is gone we can properly delete the OU. Do this by running, '_Remove-ADOrganizationalUnit -Identity “OU=Test OU,DC=chris,DC=local”_'. Obviously, it is best practice to check the contents of the OU before deleting it to make sure you are ok with executing the command.


*  **Deploying Software via GPO**

    1. The software we are going to use is PuTTY. So go to their site and install the 64-bit PuTTY installer. (make sure it uses .msi file extension.)
    2. Next we need to create a share on MGMT. I did this via Computer Management. Name the share 'Software' and have the path set to 'C:\Software'. 
    3. After this has been created place the PuTTY installer into this share. You should then be able to see this via workstation if you use the default named user.
    4. Now we need to use the Group Policy Management feature via MGMT (if it is not installed, install it). In here go into your forest, Domains, your domain, Software Deploy. Here we want to create a new GPO called 'Deploy SW'.
    5. We then want to edit this new GPO. To do so go into Computer Configuration, Policies, Software Settings. Here we want to add a software to the Software Installation file. Add PuTTY to this and make sure you are adding it via the file in the share.
    6. You should then be able to see the information displayed in the Software Installation file.
    7. To update WKS01 run 'gpupdate /force'. This will then prompt you asking if it is ok to restart. Say yes and then wait for the restart.
    8. After the restart PuTTY should be installed on the default named user account on Workstation.


*  **Confirming via Logs**

    1. First we want to check via Event Viewer. To do so go to the Windows search on Workstation and enter 'Event Viewer'.
    2. In here go to Windows Logs and then to System. In here you will find the log stating PuTTY was installed. The source will be 'Application Management Group Policy' and the message should be, 'The install of application PuTTY release 0.76 (64-bit) from policy Deploy SW succeeded.'(this may vary in the case of your PuTTY version)
    3. To check via Powershell we use the 'Get-Eventlog' command. There are a lot of ways to go about getting the output to show that one log. But the syntax I used would only display a log with the proper source and message. This command was, '_Get-Eventlog -Logname System -Source "Application Management Group Policy" -Message "The install of application PuTTY release 0.76 (64-bit) from policy Deploy SW succeeded."_'(remember the version of your PuTTY may vary in the message parameter.)


## Focus Points

* Creating an OU via Powershell | Deleting an OU via Powershell | Moving Items to a new OU Powershell
   * All of the above points are crucial and need proper syntax. This can be seen in the second body of steps labeled, 'Working with OU's in Powershell'.

* Searching the Event Log using Powershell
   * This can be seen in the last body of steps in the last step. I mention there are a lot of ways to return that log and showed the way I did it. Microsoft has a document regarding all the parameters which is what I used to discover this specific one-liner.

## Issues/Challenging Aspects


No issues were encountered in the lab