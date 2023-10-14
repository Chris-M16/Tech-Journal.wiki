## Wireguard Configuration
* Install wireguard
```
sudo apt-get update
sudo apt-get install wireguard
```
* Create wireguard keypairs on both machines. (make sure you are root when you create these)
```
umask 077
wg genkey > privatekey
wg pubkey < privatekey > publickey
wg genkey | tee privatekey | wg pubkey > publickey
```
* The following resource has detailed instructions on each step in this document, https://www.wireguard.com/quickstart/
* Create wg0 interface with the following on both machines with the ip address on the first machine set as 10.0.101.1 and the second machine as 10.0.101.2.
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.x/24
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link
```
* Before completing the next step you need to obtain the public key on both machines. You can do this by simply copying the contents of the wiregurad public key.
* Configuring as a peer
```
wg set wg0 peer <Other_Machines_Public_Key_In_Plain_Text> allowed-ips <Other_Machines_WG0_IP_Address>/32 endpoint <Real/Physical_IP_of_Other_Machine>:51900
```
* Creating Inbound Rules
    * In order for the VPN to work we need to allow UDP port 51900
    * We also need ICMP allowed, and we also need SSH allowed so we can work from one machine.
* Save the wireguard configuration on both machines with the following command:
```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
* On Xubuntu LAN add the following line to the end of /etc/wireguard/wg0.conf
```
PersistentKeepAlive = 25
```
* Stop wireguard and then start it again. Check the status to confirm it is up and working. Use the following commands:
```
wg-quick up wg0
wg-quick down wg0
wg show
```
* 
## Testing
* You should now be able to ssh to your LAN machine from the AWS machine using the IP assigned in the VPN configuration.

## Configuring Apache on AWS-Ubuntu
* Install apache2 and create a basic index.html file
* Update the config files to listen on port 8080 instead of 80
* Start the service

## Testing
* You should now be able to curl the webpage hosted on the AWS machine using the IP assigned in the VPN configuration on AWS.

## AWS to web via LAN forwarding
* On both machines add the following lines with the corresponding interface in the Interface section of /etc/wireguard/wg0.conf
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o <Network_Interface> -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o <Network_Interface> -j MASQUERADE 
```
* Once this has been added and the service was restarted run the following commands to enable forwarding on the devices:
```
sysctl -w net.ipv4.ip_forward=1 
sysctl -p
```

## Testing
* From AWS-Ubuntu you should now be able to curl a webpage on the SEC 440 environment. 10.0.6.10 is the IP for HAProxy web servers so this should work.