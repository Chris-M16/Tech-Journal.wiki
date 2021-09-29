## Groups

**Creating Groups**  -  Creating a Group is quite simple. Enter, "groupadd 'groupname'"

**Assigning Groups**  -  To add a user to a group enter, "usermod -aG 'group' 'user'"

## Permissions

### Helpful Commands to Check Permmissions

**ls -l**  -  This shows the permissions of the directory

**ls -ld**  -  This shows the permissions of the contents of the directory

### rwx directory

r=read=4 - as a file, this means it can be read. As a directory, it means the files in the directory can be listed.

w=write=2 - as a file, this means the file can be edited. As a directory, this means files in the directory can be created and deleted.

x=execute=1 - as a file, this means the file can be run as a program. As a directory, this means it can change the directory.


There are three sets of rwx. The first is for the user (or the owner of the file). The second is for the group. The third is for others (anyone not falling in either category).

An example of the permission for a directory would look like: drwxrwxrwx. # 'User/Owner' 'Group' ...........
This would mean everyone has access to everything in the directory. 

Another way of looking at this aside from rwx is by numbers. Read is equal to 4, Write is equal to 2, and Execute is equal to 1. So the above example would be a 777.

### Changing rwx permissions

chgrp  -  This is used to change the group of a directory/file. This is done by entering, "chgrp 'group' 'directory/file'"

chmod  -  This is used to change the rwx perms of a directory/file. This is done by entering, "chmod '###' 'directory/file'"

chown  -  This is used to change the owner/user of a directory/file. This is done by entering, "chown 'user' 'directory/file'"