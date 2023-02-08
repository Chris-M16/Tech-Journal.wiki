# Introduction

* In this lab we are going to shut down and then manage traffic between the LAN, DMZ, WAN, and MGMT Networks. The initial configuration of fw01 is outlined in the lab, but we had to configure fw-mgmt on our own.
* Refer to the following VYOS page for more information on firewall command syntax, [VYOS Firewall Commands](https://docs.vyos.io/en/equuleus/configuration/firewall/index.html)

## Firewall Zones creation

* The first step when creating zones is assigning zones to interfaces
    * This is done by running the following:
```
set zone-policy zone [ZONE_NAME] interface [INTERFACE_NAME]
```

## Basic Firewall Commands Prior to Rules

* The following is needed to lock down the firewall.
    * The command below sets the firewall to drop everything
```
set firewall name [ZONE_NAME_1]-to-[ZONE_NAME_2] default-action drop
```
    * The command below is used to turn on logging when the rules of the firewall are violated
```
set firewall name [ZONE_NAME_1]-to-[ZONE_NAME_2] enable-default-log
```
* _Repeat both commands above with the zones reversed_
* The following command assigns firewalls to zones
```
set zone-policy zone [ZONE_NAME_1] from [ZONE_NAME_2] firewall name [ZONE_NAME_2]-to-[ZONE_NAME_1]
```
* _Do not forget to commit and save afterward_

## Firewall Rule creation

* When creating a rule you need to run the following command every time (_in our case we used ACCEPT as our action every time_)
```
set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] action [DROP | REJECT | ACCEPT]
```
* It is also good practice to add descriptions to the rules so you can easily determine the purpose
```
set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] description "[DESCRIPTION]"
```
* The following command shows how to set an IP address as the source or destination
```
set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] **source/destination** address **address/addressRange/CIDR**
```
* When setting a source or destination port use the following
```
set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] **source/destination** port **port/portRange**
```
* To set a protocol to a firewall rule use the following
```
set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] protocol [PROTOCOL]
```
* **To allow all established connections to go through a firewall run the following**
```
set firewall name [FIREWALL_NAME] rule [RULE_NUMBER] state established enable
```
* _To delete an accidental command just replace **set** with **del** and run the command again_


## Debugging Firewall Blocks

* If logging is configured on a firewall you will be able to run the following command to view the logs
```
tail -f /var/log/messages
```
* You can use a pipe and grep to filter for certain items.
* Within here you can see what firewall flagged the alert, the src and dst port and address, and much more. These are going to be some of the most important for debugging issues.

## Exporting vyos configurations

* The following command outputs the entire configuration of our VYOS machine
```
show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
```

## Updated VYOS Configuration

* [fw-mgmt-config-week4.txt](https://github.com/Chris-M16/Tech-Journal/blob/33a03f8fc96d01501d36b3325a80b08372876632/SEC-350/fw-mgmt-config-week4.txt)
* [fw01-conf-week4.txt](https://github.com/Chris-M16/Tech-Journal/blob/33a03f8fc96d01501d36b3325a80b08372876632/SEC-350/fw01-conf-week4.txt)