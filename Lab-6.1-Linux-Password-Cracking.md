## Grabbing Password Hashes

* Password hashes on Linux are stored in /etc/shadow
* In just about every case the Linux accounts that are created manually (by a person or script made by a person) are at the bottom of the file. Therefore using **tail** allows for us to grab the accounts applicable.
* We can also check /etc/passwd to see all the user names and in here we can see the UID of each user. Any user with a UID of 1000 or higher is a user created account. Meaning it should have a hash.
* Below is the command used to grab the last three accounts in /etc/shadow:
```
tail -n 3 /etc/shadow
```
* /etc/shadow file is formated with like the following:
```
Username:$6$sA14$fdsghSDFGHre/dfg#=gdfg:13064:0:99999:7:::
```
* :'s are used to divide fields. 
* $'s are used in the second field (Username:SECOND FIELD:) to separate the hashing algorithm used, the salt used, and the password hash.
* Username = username of account
* $6 = hashing algorithm used ($1 = MD5, $2a = Blowfish, $2y = Blowfish, $5 = SHA256, and $6 = SHA512)
* sA14 = the salt used to encrypt the hash (makes it harder to crack the hash)
* fdsghSDFGHre = The password hash generated using the Salt
* 13064 = minimum # of days between password changes
* 13064 = maximum # of days password is valid
* 7 = # of days prior to password expiration that user is warned

## Unshadow
* This tool is used to combine /etc/passwd and /etc/shadow files. This creates a file that is readable by password crackers
```
unshadow /etc/passwd /etc/shadow
```
* In our case we used tail -n 3 to grab the last three entries of each file and then output these to files and used those new files in the command.

## John The Ripper
* To run John the Ripper the following command is optimal:
```
john --wordlist=rockyou.txt --format=sha512crypt unshadowed.txt
```
* rockyou.txt = wordlist to use when attempting to crack
* sha512crypt = the encryption used (setting this parameter can speed up scans by quite a bit)
* unshadowed.txt = the file created when using unshadow on /etc/passwd and etc/shadow

## Hashcat
* Optimal command for hashcat use:
```
hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt rockyou.txt
```
* -m = method or algorithm that produced the hash
* -a = attack mode
* -o = output file (cracked.txt)
* unshadowed.txt = unshadowed file
* rockyou.txt = wordlist to reference while cracking
* Parameters for hashcat refer to specific values like 1800 in the example above. Reference the following link to see all of these values, https://hashcat.net/wiki/doku.php?id=hashcat.

## Reflection
* Password Cracking is very resource intensive, and without good resources it can take a very long time. The length of the list of hashes and the wordlist provided also factor into this.
* These tools are very cool and quite smart. I found it more interesting understanding how linux creates password hashes with salts. Salts were new to me and make me feel a lot safer even though I have seen how easy it still is to crack.