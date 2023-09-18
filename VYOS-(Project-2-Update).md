* Click on the links below to view VYOS configuration for the corresponding machines:
* [VYOS01](https://github.com/Chris-M16/Tech-Journal/blob/master/SEC-440/week2/vyos01)
* [VYOS02](https://github.com/Chris-M16/Tech-Journal/blob/master/SEC-440/week2/vyos02)
* These configurations were gathered by using the following command
```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```
* Configuring these VYOS machines to work for this lab was not too difficult. I just took it in steps according to my plan and everything worked out perfectly. In the end, the configuration was not much different from the other networks.