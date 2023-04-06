# Introduction
The goal of this project was to provide a remote systems administrator access to RDP to MGMT02 from Traveler. We had the choice to choose any VPN solution to accomplish this goal.

## Pre Project
* Previous labs had us configure MGMT02 to have remote desktop enabled. If this is not enabled, enable it.

## First Step - Traveler
* The first thing you need to do is install wireguard on Traveler.
* Once this is installed create a blank tunnel and record the public key of the tunnel.

## Edge01 (VYOS) Initial Wireguard Configuration
* To configure Wireguard on Edge01 you need to use the following commands:
```
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wge peer traveler-chris allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer traveler-chris public-key **<TRAVELER-PUBLIC-KEY>**
set interfaces wireguard wg0 port '51820'
run generate pki wireguard key-pair install interface wg0
commit
save
```
* After running the last command a public key will be output to the console. You need to record this as we need it for the tunnel on Traveler.

## Configuring the Tunnel on Traveler
* Edit the blank tunnel you created in the first step of this documentation and configure the tunnel to look like the below configuration:
```
[Interface]
ListenPort = 51820
PrivateKey = **<AUTOMATICALLY-GENERATED-WITH-CREATION-OF-TUNNEL>**
Address = 10.0.99.100

[Peer]
PublicKey = **<EDGE01-PUBLIC-KEY>**
AllowedIPs = 10.0.99.1/32, 172.16.200.0/28
Endpoint = 10.0.17.114:51820
```
* Save this updated configuration and launch the tunnel
* You should be able to ping 10.0.99.1 and the endpoint 10.0.17.114

## Configuring the Firewalls
### Edge01
* On Edge01 you need to create a new zone **WGD**. This can be named whatever you want I named it WGD for wireguard
* Configure this new zone to use interface wg0
* Then create the following firewall configuration for WGD-to-LAN:
```
default-action drop
enable-default-log
rule 10 {
    action accept
    destination {
        address 172.16.200.11
    }
    source {
        address 10.0.99.100
    }
}
```
* Set the zone-policy between WGD and LAN via the following
```
set zone-policy zone LAN from WGD firewall name WGD-to-LAN
```
* Configure LAN-to-WGD with the following rule:
```
default-action drop
enable-default-log
rule 999 {
    action accept
    state {
        established enable
    }
}
```
* Set the zone-policy between WGD and LAN via the following
```
set zone-policy zone WGD from LAN firewall name LAN-to-WGD
```
* Commit and Save

### FW-MGMT
* Configure LAN-to-MGMT to have the following rule (we have a rule created from a previous lab that should have everything configure except the source address. Configure the source address to make this secure.):
```
rule 6 {
    action accept
    destination {
        address 172.16.200.11
        port 3389
    }
    protocol tcp
    source {
        address 10.0.99.100
    }
}
```
* Commit and Save

## Confirmation
* To confirm everything was configured properly you should be able to RDP to mgmt02 via its IP (172.16.200.11) from Traveler when connected to the Wireguard tunnel.
* If this does not work check the logs on the firewalls (tail -f /var/log/messages)
* Another troubleshooting step would be to check that the public keys were transferred properly.