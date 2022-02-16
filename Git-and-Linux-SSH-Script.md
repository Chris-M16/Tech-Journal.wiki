# Objectives

*  Setup our GIT Repository & setup the structure
*  Get familiar with Git via the command-line
*  Set up a script to create passwordless users via ssh

## Lab Process

*  **Docker01 Git Setup**

    1. Install 'git' if you do not already have it installed.
    2. From your root user's root folder clone the repo (repository) using, 'git clone https://github.com/username/tech-journal-name'. Fill in username and tech journal name according to your repository URL.
    3. You can now access the Tech Journal directory. Here you want to create the beginning of the repo's structure. You want a directory inside called SYS265. Inside SYS265 create another directory called docker01. Then copy any important config files you can think of into your docker01 directory. (examples: 00-installer-config.yaml, cloud.cfg, docker-compose.yml, hosts)
    4. Creating a README.md file. Enter, 'echo "docker01 configuration" >> README.md'. This is simple appending the text to the file. 
    5. Add, commit, and push. Add by entering, 'git add .'. Since it is our first time on this device we want to check the status, 'git status'. Then we want to set up some configuration, 'git config user.email your_email_address@gmail.com' and 'git config user.name your_git_username'. Then commit it, 'git commit -m "message for commit"'. Finally push it, 'git push'. (note: you will have to set up your git account to use access tokens for your password). This should all be visible in your repo via a web browser now.
    6. To quickly recover any removed files from the repo simply enter, 'git checkout .'.


*  **MGMT01 GIT Setup**

    1. To get GIT on windows you have to install it via their webpage. Just enter 'GIT' in google and it should be the first link. Here download the 64-bit GIT windows setup.
    2. Launch the download and keep all the defaults when going through the setup wizard.
    3. Open the application and change the directory to desktop. From here we will clone the directory by entering, 'git clone https://github.com/git_username/git_repo'. This will prompt you with a login field if your repo is private.
    4. In the repo directory we went to the directory SYS265 and created a new directory for MGMT called 'mgmto01'. Here we created a README.md file containing the text hostname which we later changed to output the actual hostname using the hostname command.
    5. After this we did the same add, commit, and push steps as before from 'Docker01 GIT Setup'. Here regardless of your repo being public or private, you will be prompted with a window to log in. After this, the file will be viewable via your web browser.


*  **Syncing Docker01**

    1. Since we just uploaded changes we made on MGMT to the repo we need to update Docker. We do this by going to our repo directory and entering, 'git pull'. After entering a username and token your directory will be updated to the repo and will contain everything you did on MGMT.


*  **Hardening SSH**

    1. To start we need to install GIT on web01. After this, we will clone our repo here.
    2. We then configured some new directories from SYS265 by entering, 'mkdir -p linux/{public-keys,centos7}'. This creates the directory linux and then contains the other two inside of linux as directories. 
    3. We then created a file called 'secure-ssh.sh' in the centos7 directory. We then entered, 'chmod +x centos7/secure-ssh.sh' from the linux directory. The contents of this file are not important as of now. We just had comments to tell us what to do.
    4. After all this we will add, commit, and push to GitHub as we did in 'Docker01 GIT Setup'.


*  **Key Creation and Process**

    1. On WEB01 in the public-keys directory we made enter, 'ssh-keygen -t rsa -C "SYS265"' Make sure you do not answer any of the prompts with any character. Only hit enter when a prompt is shown.
    2. We then want to copy this key into our .ssh folder by entering, 'cp ~/.ssh/id_rsa.pub .'.
    3. After this add, commit, and push.
    4. Then on Docker01 pull the repo to sync it up.


*  **Creating Passwordless Accounts**

    1. To create a passwordless account you first enter, 'sudo useradd -m -d /home/sys265 -s /bin/bash sys265'.
    2. Then, 'sudo mkdir /home/sys265/.ssh'.
    3. Then, 'cp ~/Tech-Journal/SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys'
    4. Then, 'sudo chmod 700 /home/sys265/.ssh' and 'sudo chmod 600 /home/sys265/.ssh/authorized_keys'
    5. Finally, 'sudo chown -R sys265:sys265 /home/sys265/.ssh'
    6. To put this in a script we just enter the same lines in a script file. The only difference is we want to get the user's input. We do so by using 'read variable' and then we use $variable and it will enter whatever they entered. The only other change in all of the commands is in the first command. We want to add another parameter, '-p '*''. Add that and it will save the password as blank for the user. 
    7. After you have created this passwordless user on Docker01 we can now SSH from WEB01 into Docker01 using this newly created account and it will not ask for a password.

[This is a link to my script file in my repo](https://github.com/Chris-M16/Tech-Journal/blob/master/SYS265/linux/centos7/secure-ssh.sh)


## Issues/Challenging Aspects


* The first issue I encountered was when I got onto my web01 box. For whatever reason, it would not take the authentication token that I had used for docker01 and mgmt01. So I had to create another authentication token. This took a lot longer to figure out than anticipated.
* The other issue I encountered was making the script. I had tried at least five different approaches to making users passwordless. After a bunch of trials, I realized I was running the script on WEB01 when I was intended to be running it on Docker01. So make sure to upload the script and then pull it to docker01 so you can run it there.
* Also, I accidentally created a password on the public key without realizing and I had already pushed it and pulled it on other devices. So I had to go through a confusing process of removing, adding, committing, and pushing until I got it all set up properly.

## GIT/SSH/Keys

* Everything we did with all of these topics can be seen clearly laid out in my lab. 
* GIT add, commit, and push can be seen in the first section, 'Docker01 GIT Setup'.
* SSH can be seen in the last section and it even includes the script I used in the lab at the bottom of that section. 
* Keys can be seen in the second to last section, 'Key Creation and Process'. The only other part to do with keys would be in the final section when creating the new passwordless account.