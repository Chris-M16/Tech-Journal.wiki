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

* Creating each one liner took a bit of time and research. 
* My first attempt was with ping and I was attempting to grep my first grep to get the IP that was output. However, I realized that I could just use the variable from the for loop to echo the IP.
* Fping was a bit confusing and I was informed by someone else in the class about using -sg. These options/parameters are not actually documented on fpings documentation. But they did the exact task at hand. The only thing I added was --quite to hide the hosts not up.
* Nmap took a bit of research. -oG - allowed for the contents to be output in a much easier to read format. The only other new part was using cut. However, this command is straightforward and allowed us to select the IP only.
* I enjoy creating scripts or in this case one liners as they challenge you and are very rewarding to complete.