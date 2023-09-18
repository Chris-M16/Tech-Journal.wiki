# Preparation
* This documentation does not take into consideration preparation steps. Refer to VYOS configurations or the plan for the project for more information.

### HAProxy Configuration
* The following resource was used to develop my HAProxy Configuration, https://webhostinggeeks.com/howto/how-to-setup-haproxy-as-load-balancer-for-apache-on-ubuntu/
* The first step was to install HAProxy on both HA1 and HA2. This may require you to update your installer.
* Once you have this installed, you need to edit the haproxy.cfg file.
* In this file, you need to add the lines seen in the image below to the end of the file.
* After this restart the HAProxy service, and if it has not been enabled yet do so.
* The following image is a screenshot of the config I added to HAProxy, it can also be found [here](https://github.com/Chris-M16/Tech-Journal/blob/master/SEC-440/week2/haproxy.cfg) (this is the same for both HA1 and HA2): 
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/9fa307a8-15ef-499a-8953-08d6479fc91c)


### Keepalived Configuration
* The following resource was used to develop my Keepalived Configuration (it did not contain the exact configuration I needed but it was my main source), https://www.redhat.com/sysadmin/keepalived-basics
* The first step was to install keepalive on both HA1 and HA2. This may require you to update your installer.
* Once you have this installed, you need to create keepalived.conf in the /etc/keepalived directory.
* In this file, you need to add the lines seen in the image below.
* After this restart the service, and if it has not been enabled yet do so.
* The following image is a screenshot of the config file for Keepalived, there is a difference between HA1 and HA2 here. The screenshot below shows HA1, the only difference between HA1 and HA2 is the line that says state MASTER (on HA2 it is, state BACKUP), and the line that says priority 200 (on HA2 this is, priority 100). These differences can be seen when viewing their configs. These can be found here [HA1](https://github.com/Chris-M16/Tech-Journal/blob/master/SEC-440/week2/keepalived.conf.HA1) and [HA2](https://github.com/Chris-M16/Tech-Journal/blob/master/SEC-440/week2/keepalived.conf.HA2)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/0ab6b0f6-a533-453b-a505-fb5f52b20869)
