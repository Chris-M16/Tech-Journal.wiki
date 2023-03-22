## Capturing Traditional Webshell Web Traffic
* We put a traditional webshell on pippin again so that we could remotely execute code. This was done through the FTP server.
* After this we run a command via the URL and capture this traffic with a filter of port 80.
* When following the TCP stream we can see the content output from the command via the webshell clear in the TCP stream.

## Weevely
* To setup a weevely PHP agent you need to run the following,
```
weevely generate <password> <agent_name.php>
```
* <password> = desired password
* <agent_name.php> = desired name of PHP file (include .php)
* After this has been created you then need to put this file on the vulnerable host (pippin). Once again use the FTP server to put this new php file in the upload directory.
* Once this is in the upload directory run the following weevely command to have encrypted command execution,
```
weevely <target_url> <password>
```
* <target_url> = the URL of target. For us in this lab it was HTTP://10.0.5.25/upload/<agent_name.php>
* <password> = the password set when creating the agent name.
* Once you run this you are connected and can run commands via the command prompt.
* You can capture this traffic via wireshark with a filter for port 80 and you will notice that following the TCP stream will show that the contents are encrypted and you cannot see the output like you did in the traditional webshell.