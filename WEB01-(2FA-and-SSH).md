## Two Factor Authentication (2FA)
* I used the following resource to configure 2FA on Web01 for SSH connections: https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7
* This resource provided perfect documentation and it was easy to follow. The commands and steps can be seen below:
1. sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
2. sudo yum install google-authenticator
3. google-authenticator
* Answer yes for all prompts.
4. Scan the QR code and follow directions
5. sudo nano /etc/pam.d/sshd
6. Add the following line to the following file 
* **FILE** = /etc/pam.d/sshd
* **LINE** = auth required pam_google_authenticator.so nullok
7. Change two lines in the /etc/ssh/sshd_config file. Uncomment **"ChallengeResponseAuthentication yes"** and Comment **"ChallengeResponseAuthentication no"**.
8. Add the following line in the following file:
* **FILE** = /etc/ssh/sshd_config
* **LINE** = AuthenticationMethods publickey,password publickey,keyboard-interactive
9. Comment out the following line in the following file:
* **FILE** = /etc/pam.d/sshd
* **LINE** = #auth       substack     password-auth
10. Restart SSH and 2FA should now work when sshing.

## Other SSH Configurations
### Disabling SSH connections for the Root user
* Change the following line from yes to no in the following file:
* **FILE** = /etc/ssh/sshd_config
* **LINE** = PermitRootLogin = Yes