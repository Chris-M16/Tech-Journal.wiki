# Syslog Server
## Syslog Installation

* To install Syslog on your Linux machine use either yum or apt depending on what you have. In the case of Lab 1.1 the following command was run, 'sudo yum install rsyslog'.
* Confirm or say yes to the prompts asked when installing Syslog.
* After installing the service enable it and start it.

## Firewall Configuration

* To allow Syslog communication to be established port 514 needs to be open for both TCP and UDP.
* To do so use the following command, 'sudo firewall-cmd --permanent --add-port 514/tcp'. To set it for UDP switch TCP to udp.
* After both of these have been run we need to reload the firewall. Do so by running, 'sudo firewall-cmd --reload'
* To confirm these ports were added to the list of open ports you can run, 'sudo firewall-cmd --list-all', you should see both ports under the ports category.

## Syslog Configuration

* The Syslog config file is located here, '/etc/rsyslog.conf'.
* The only thing that needs to be modified is uncommenting four lines.
* You need to uncomment the following lines, 'module(load="imudp") # needs to be done just once' & 'input(type="imudp" port="514")' these lines are under the '# Provides UDP syslog reception' & 'for parameters see HTTP://www.rsyslog.com/doc/imudp.html' lines. All you need to do is delter the '#' at the beginning of the two lines to uncomment them.
* The only difference between the instructions in the previous step and the TCP section is everywhere it says udp replace it with TCP. So '# Provides TCP syslog reception' and even the lines being uncommented, 'module(load="imtcp")'. 
* After these changes have been made to the config restart the service.
* To check that rsyslog is listening run the following command, 'netstat -tupan | grep 514'. This should display TCP, TCP6, UDP, and UDP6 all with port 514.

# Syslog Client
## Syslog Setup

* Install rsyslog on the client.
* Enable and start the rsyslog service.
* Create the following file, '/etc/rsyslog.d/sec350.conf'
* In this file add the following, 'user.notice @172.16.50.5'
* After that has been saved restart rsyslog on the client.
* On the client you can send a message to the server by running, 'logger -t test TESTFROMWEB01TOLOG01' TESTFROMWEB01TOLOG01 = the message that will be sent.
* To view the message you need to go to the machine hosting the server and run, 'tail -f /var/log/messages'
