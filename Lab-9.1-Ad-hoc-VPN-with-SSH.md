# Introduction
* Goal of the lab = create a remote port forwarding tunnel such that connections to a local port on say traveler will traverse an ssh tunnel from traveler to jump and then be forwarded to a system of your choice, say mgmt02.


## Firewall Settings
* We need to allow the RDP port and protocol (3389/tcp) to the IP of MGMT02 on both edge01 and fw-mgmt. On edg01 this should be added to DMZ-to-LAN, and on fw-mgmt LAN-to-MGMT.

## Enable RDP
* On the machine that you are trying to rdp to (mgmt02) you need to enable remote connections to the device.
* There are a few places this can be changed. Either in Remote Desktop settings or in System Properties.

## Configuring the tunnel via SSH
* The command I ran on traveler to setup a tunnel through jump to mgmt02 is 
```
ssh -N -L 127.0.0.1:13389:172.16.200.11:3389 chris-jumps@10.0.17.114 -i .\.ssh\assessment
```
* After this connection was established I was able to use RDP to 127.0.0.1:13389 and it connected me to mgmt02.