## Introduction

* The goal of this lab was to create a one-liner for various tools that could ping a range of IPs and then output ONLY the IP addresses that were active (returned a ping).

## Commands

* Ping
```bash
for ip in $(seq 2 50); do ping -c 1 "10.0.5.$ip" | grep -lz " 0% packet loss" && echo "10.0.5.$ip">>sweep.txt ; done
```
* FPing
```bash
sudo fping --quiet -sga 10.0.5.2 10.0.5.50 >> sweep2.txt
```
* Nmap
```bash
sudo nmap -n -vv -sn 10.0.5.2-50 -oG - | grep "Up" | cut -d ' ' -f 2 >> sweep3.txt
```

## Reflection

*