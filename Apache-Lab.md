# Apache installation and firewall-cmd configuration
Installing Apache is quite straightforward. I have past experience so the main parts were a breeze. 

This section focuses on the main parts of the setup of Apache. An example of something that could be missing from this is creating a sudo user. This is not to say that it is not an important security function. Rather it is not a necessity of setting up Apache. I included everything that was needed or that I felt fit in well.

Main Parts:

* Downloading Apache via, "yum install httpd"
* Setup Firewall ports, 80 and 443, via "firewall-cmd --permanent --add-port='port#'/tcp"
* Reload firewall via "firewall-cmd --reload"
* Use systemctl to enable and start httpd.
* Getting rid of the welcome.conf file. I did not fully remove it, I renamed it to disable its function via, "mv welcome.conf welcome"
* Creating an index.html file is quite simple. I used a simple HTML code to set up the title and body.

New Parts:

* Disable Remote Root ssh access. This is a step we have done before but it is a semi forgettable step that is good to keep in mind. To do this you edit the /etc/ssh/sshd_config file. Look for the line that says, "PermitRootLogin ". This line is usually commented out so you will need to make it a part of the actual config code/file and set the value to no. This will disable any login attempts via root from ssh.
* PHP was a completely new aspect. To install PHP we used, "yum -y install php." After this, we created a file called, "index.php" in the /var/www/html. This file contained a code that printed one line and then ran a loop printing out x is now "#", this loop simply added 1 to the number each time and stopped at 10.
# Linux Domain Join
Past configurations were set up that included IP addresses for all fields and included the domain name.


* The first step was to install realmd. We used this command to install it, "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd"
* The command used to join the domain was, "realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local"
* You can then check that this command worked by entering, "realm list". Look for the domain name field and it should show the appropriate name.
* After this you can connect via ssh by using a domain login. This looks like, "ssh alcie@chris.local@web01-chris". Also, after the completion of this lab, you should see WEB01 in the computers section of the Active Directory.