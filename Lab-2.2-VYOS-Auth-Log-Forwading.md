## Pre Setup

* Before making this adjustment it is highly suggested to change your password. 

## Setting Up Auth Log Forwarding

* In configuration run the following command, 'set system syslog host 172.16.50.5 facility authpriv level info'
* Commit and save this configuration change.

## Testing Auth Log Forwarding

* To confirm that this has worked attempt to ssh into the VYOS machine (fw1) and fail your login by mistyping a password or using a user that does not exist.
* After this has been done you can go onto log01 and in the /var/log/remote-syslog run 'tree .'. This will output the directories in the directory and the files within the directories. 
* You should see a fw1 directory with at least an sshd file in it as this is where we failed our logins.