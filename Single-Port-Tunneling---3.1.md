## Forward Tunnel
* The first scenario involves a target-based web server listening only to localhost. We do have SSH access as a limited user to that host but cannot browse directly to the vulnerable web service.
* The following command was used to forward tunnel
```
ssh -N -L 0.0.0.0:9111:10.0.17.200:8111 christopher.mchugh@cyber@10.0.17.200
```
* 8111 = the port the HTTP server is running on
* 9111 = the port to connect to
* This command will now allow you to connect to the webpage using 127.0.0.1:9111 or you can curl the webpage with the following command
```
curl http://127.0.0.1:9111
```
## Reverse Tunnel
* Let's say you don't have direct ssh access to the target but rather you have an interactive console like a reverse shell that you acquired during the process of landing a foothold on the target.  Maybe the target doesn't have ssh services running at all.  We can still use the ssh client on the target to create a tunneling condition with the target.  In this case Kali would be the ssh server.  Great care needs to be taken so that your target doesn't actually reach over and exploit you.
* Create a keypair on the target without interactive prompts using the following command:
```
ssh-keygen -N "" -C throwaway -f throwaway
```
* throwaway = name of the keypair
* Copy the public key to the .ssh/authorized_keys file on your host.
* Confirm SSH is running on your host.
    * In some scenarios you may need to modify /etc/ssh/sshd_config to allow public key lobins
* Run the following command to establish the reverse tunnel
```
ssh -o StrictHostKeyChecking=no -T -R 7000:localhost:8111 throwaway@10.0.17.70 -i throwaway
```
* -i throwaway = the path to the private key.
* throwaway@10.0.17.70 = the user on your local host and your IP address
* 7000:localhost = the port you will be able to access the webpage from locally
* localhost:8111 = the port the webpage is running on.