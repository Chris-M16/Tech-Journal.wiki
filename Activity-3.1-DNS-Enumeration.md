## Introduction

* Expand on last week's scripts
* Leverage DNS services to find more information about the targets on networks

## DNS Enumeration

* DNS resolution via specific DNS servers is possible via commands.
    * nslookup [_host_] [_dns server_]
    * nmap [_host_] --dns-servers [_dns server_]
* Resolving an IP or host through different DNS servers may provide different answers. Or in a pen testing circumstance, it may allow you to get a positive resolution whereas by default it does not.

## Reflection

* In general a lot of the lab consisted of achieving the same purpose. However, it was done in various ways. Thus allowing us to be prepared for multiple approaches.
* Range is not a function of bash you need to use seq. 
```
${seq 1 249}
```
* Nmap reverse lookup is great for IP lookup
* Overall this activity took time as I had to mess with the syntax for various commands. However, I had no real issues other than permission issues which may be due to the directory being linked to my GitHub. This issue is not too concerning as root user can still perform the needed commands.