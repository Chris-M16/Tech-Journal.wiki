## SUID Hunting
```
find / -perm -u=s -type f 2>/dev/null
```
* This command will output all SUID programs.
* You can specify a specific directory to look in where the / is after find (example in our label we did: find /etc ....)

## World Writable Hunting
```
find / -not -type l -perm -o+w 2>/dev/null
```
or
```
find / -perm -0002 -type f -print 2>/dev/null
```
* Both commands above will work and get the job done.
* You can specify a specific directory to look in where the / is after find (example in our label we did: find /etc ....)
* When using these commands you will most likely see some false positives in certain directories like /sys and /proc