# Objectives

* Create an organizational unit (OU) in our domain.
* Create a group policy that enforces various options.
* Apply settings to the groups and computers in the newly created OU.


## Lab Process


*  **OU Struction Creation**

    1. Open up Active Directory Users and Computers on Windows Server
    2. Right Click your domain and create a new Organizational Unit. (named SYS255)
    3. In this new OU that has been created, create three new OU's called Accounts, Computers, and Groups


*  **Creating Users and Groups**

    1. Within the account OU directory create three new accounts named Bob, Alice, and Charlie. **Make sure to uncheck box** 'must change password at next logon' for all accounts.
    2. Move your workstation from your previous location (domain computers folder) to the newly created Computers OU
    3. Within the Groups OU create a new group. The name we used was 'custom-desktop'. **Group Scope = Global & Group Type = Security**
    4. Add the users you want to this group. (in the lab we used Alice and Bob)


*  **Creating a User Policy**

    1. Open up Group Policy Management from tools. Go to SYS255 OU created previously. Right-click this and create a GPO.(in the lab we named it sys255-desktop)
    2. Double click the new GPO you created and you should see the main part of the screen split in two. The top half being Links and the bottom half being Security Filtering.
    3. In security filtering add 'custom-desktop' and then remove 'Authenticated Users'. Also, add 'Domains Computers'.
    4. At the top go-to Delegations Tab. Then go to advanced. Here uncheck 'Apply Group Policy' and select Deny.


*  **Removing the Recycle Bin**

    1. In Group Policy Management under User Configuration go to policies then Administrative Temp then Desktop. Here you will look for 'Remove Recycle Bin icon from desktop'.
    2. Edit this policy and enable this setting. After this click Apply and then ok.
    3. To check that this worked logon to Workstation as Alice and the Recycle Bin should not be there.


*  **Disabling Last Login**

    1. Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin.
    2. The Security Filter on this policy should be applied to Domain Computers (not Authenticated Users) similar to earlier.  Then edit the policy so that the "Do not display last user name" is enabled.
    3. To check that this worked use an elevated domain admin cmd to enter 'gpupdate /force' then after that is done enter 'gpresult /scope computer /r'. Here you should see right in the middle 'DiasbleLastLogin'.
    4. You can also check by signing out and looking at the bottom left when you are presented with the sign-in window. There should be no users listed there.

