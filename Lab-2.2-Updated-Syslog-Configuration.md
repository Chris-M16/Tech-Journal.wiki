## Introduction

* This documentation aims to update our previous Syslog configuration on log01 (Server) to use a custom Syslog config file that will dynamically create and name files based on hostname, date, and process name.

## Pre-Custom Config

* Previously we had uncommented four lines. Two lines were used to provide UDP Syslog reception and the other two lines were used to provide TCP Syslog reception 
* Before our custom config will work we need to re-comment these lines out.
* Once this is done we can get the custom config file.

## Custom Config

* You can either use copy and paste via google chrome, some form of sending files, using wget to install the file, or rewrite it in a new file based on the following [link](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf)
* You want this file to be in the /etc/rsyslog.d/ directory. So the path should look like /etc/rsyslog.d/03-sec350.conf
* After this file is in place with the write config restart the rsyslog service

## Testing Custom Config

* To confirm this is working we need to send a test message from one of our clients. In the case of the lab, we used web01.
* Run, 'logger -t SEC350 Testing web01->log01 custom rsyslog configuration' on web01.
* On log01 we will run, 'ls -lR --color /var/log/remote-syslog/'. You should see an output of a directory and a file in the directory. The directory should be web01 as that is the hostname.
* After this we can cat that log file within the web01 directory to see that our message came through.
* If all this is correct the new custom config is functioning accordingly. 