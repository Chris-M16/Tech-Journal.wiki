# Introduction
* The goal of this activity was to learn a method of getting into a single-user Kali shell.
* The reason we are learning this is it may help for gaining access to a machine, or it could help if passwords are lost, or if the machine cannot handle its GUI.

## Breaking Into Kali

* The first step to breaking into kali is to restart the machine and as it is restarting press the space bar (or spam it until a menu appears).
* Once the menu appears select the top option, "Kali GNU/Linux".
* In here you will look for the line that say, "linux". At the end of this line add the following (in our case the line ended with the word splash), "single init=/bin/bash".
* Once this is added use CTRL+X to save the file and exit it.
* After this a few things will appear but in the end you will be in a root console.
* Once in here you need to mount the "/" directory by using the following command, "mount -rw -o remount /"
* Once this has been done you can now change the password of the root user. "passwd"
* You can use "df -h" to see that the "/" directory is mounted
* To clean up for this lab we run, "sync", and then "umount /".
* After this turn the machine off and turn it back on (performed on VM)