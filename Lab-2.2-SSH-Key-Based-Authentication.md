_I used the following website for the information below [SSH Keys](https://www.ssh.com/academy/ssh/copy-id)_

## Generating a Key

* On the machine in which you intend to SSH to others from create your public/private RSA key pair by running the following, 'ssh-keygen'
* You can just hit enter to the prompt asking for the file to save it to.
* To make it so there is no password required for SSHing hit enter when prompted for a passphrase. (DO NOT TYPE ANYTHING)
* After this your key has been generated.

## Copying the key to other hosts

* On the machine you intend to run ssh on enter, 'ssh-copy-id [username]@[host-ip]' For example in our lab we ran, 'ssh-copy-id chris@172.16.150.5'
* When you run this you need to say, 'yes' to the first prompt. Then you will enter the password of the user on that host.
* After this you should be able to ssh without needing to provide a password. (ssh chris@172.16.150.5)