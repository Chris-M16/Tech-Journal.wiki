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