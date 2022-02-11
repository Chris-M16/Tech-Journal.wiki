# Objectives

*  Get comfortable working on Ubuntu box
*  Get comfortable with some basic Docker $ docker-compose commands
*  Create a WordPress using docker-compose

## Lab Process

*  **Configuration** (the process is different due to this being an Ubuntu box)

    1. Like usual start off with changing the Network Adapter to the LAN.
    2. First we want to create a new sudo user. This is different as we do now use 'useradd' we use 'adduser'. Using adduser will create a directory and store much more information on the account. I provided the name of the account as well as some random information to fill the other fields. I then added the account to the 'sudo' group as there is no wheel group. Also, do not forget to set the password for this account.
    2. We then want to set all the usual network configurations. This is different on ubuntu as we do not have nmtui.
    3. We have to use an editing tool to edit this specific config file, '/etc/netplan/00-installer-config.yaml'. (formating is weird so follow the process of this source, [Configure Network on Ubuntu](https://vitux.com/how-to-configure-networking-with-netplan-on-ubuntu/))
    * A few notes, 
        1. Do not capitalize any of the words.
        2. Include both the IP of your DNS server and your search domain under the nameservers section. (10.0.5.2, name.local)
        3. Where it says DEVICE_NAME you want to delete that and enter the name of the ethernet (you can find this in 'ip a' look for the cable that has your DHCP address, it should be ens followed by some number.)
        4. Also you do not want it to be titled 'gateway' you want it to be 'gateway4'.
    4. To apply these changes enter 'sudo netplan try' (this will test that the configuration is viable). After this enter 'sudo netplan apply' (this applies the changes).
    5. I could not figure out how to restart the specific service so I just restarted all systemctl services. 
    6. After this it is best to check that it was configured properly by entering 'ip addr' and looking for the proper information. You can also try pinging around to other devices on your network.
    7. I personally went through the process of setting up realmd and joining the realm on ubuntu which was slightly different than doing so on CentOS. However, this is not necessary for the lab so I will be leaving this out.
    8. Next I started the process of changing the hostname. To do so I edited '/etc/hostname'. In here you should only have one line of text and that should be the first line saying docker01-yourname.
    9. In the cloud.cfg file make sure disable_root=true and make sure to go to the sshd_config file and set PermitRootLogin to no. These will disable root login.
    10. The final process of the setup was to add the DNS records to our DNS manager. This is the same as every other device just substituting the right IP and hostname.


*  **Installing & Setting up Docker** (Steps 1-3 of this [Link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04))

    1. First update apt by entering, 'sudo apt update'
    2. Then enter, 'sudo apt install apt-transport-https ca-certificates curl software-properties-common'.
    3. Enter, 'curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -'
    4. Then enter, 'sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"'
    5. To make sure we are installing from Docker repo so enter, 'apt-cache policy docker-ce' and look for ubuntu-focal.
    6. Now install docker using, 'sudo apt install docker-ce'
    7. To check that this worked enter, 'systemctl status docker'


***


*  **Continuation**

    1. Since docker can only be run by the root user or users in docker we have to add our user to the docker group (this is to avoid having to enter sudo all the time). Enter the following command as the root user, 'sudo usermod -aG docker 'yourname''.
    2. Then use su to login to that user and enter, 'groups', to check if you are in the docker group.
    3. Another way to confirm this is by entering docker as that user. It should display a long list of information regarding the program.
    4. To follow this up in the lab we did 'docker run hello-world' this was to show us the process docker uses when local libraries do not have the specified image.


*  **Installing Docker Compose** (this was done by following step 1 of this [link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04))

    1. Enter, 'sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose'
    2. Then enter, 'sudo chmod +x /usr/local/bin/docker-compose'
    3. To confirm that this process worked enter, 'docker-compose --version'


*  **Important commands used in the remainder of the lab**

    1. 'docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"' This command pulls down an Arch Linux based docker image, invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container. We can enter 'docker image' to see a list of downloaded images.
    2. To print current Ubuntu version enter, 'cat /etc/lsb-release'. To print the current version of our machine's Linux kernel enter, 'echo "Current Kernel is: $(uname -a)"'. That command will also invoke a container of the stored Ubuntu image as well as an interactive bash command prompt. The final command here will print out the kernel that the Ubuntu container is using. Here is that command, 'docker run -it archlinux /bin/uname -a'
    3. This command will pull the image, application, and dependencies that are associated with a simple python web application, 'docker run -d -P training/webapp python app.py'. In the last line of the output, you should see something similar to 'a port#->5000/tcp', that port # is the port we will use to access this image via a web browser. You can either enter 'http://yourip:port#' or 'http://yourhostname:port#'. To check the information of this app we enter, 'docker ps'. In here the last two words, after the port, (formated like word#1_word#2) you will need to take note of. These are used to stop the testapp. To do so enter, 'docker stop word#1_word#2'. To check that this worked enter, 'docker ps' there should be no information under the headers.


*  **Setting up WordPress using Docker** (this was done by following the instructions on this [link](https://docs.docker.com/samples/wordpress/))

    1. Create a project directory called 'my_wordpress' and change into this directory.
    2. In step three on this website it shows you what to input into your 'docker-compose.yml' file. (This file does not exist, we create it in this step as well.)
    3. Now enter, 'docker-compose up -d' from the project directory. This is important as the -d is only functional in the correct directory.
    4. Now we can browse to, 'htpp://localhost:8000'. (if this does not work drop the port for now) Now you can set up your WordPress like you normally would.
    5. To just shutdown the WordPress database enter, 'docker-compose down'. If you wanted to clear the WordPress database as well you would add, '--volumes' to the end of that line. (which we do not want to do)


## Issues/Challenging Aspects


    * The biggest issue I experienced with this lab was finding accurate documentation. This was only an issue in the beginning when I was trying to set up the network configuration and other basic starting steps.
    * Also using adduser instead of useradd tripped me up at first.
    * The trickiest part I did was join the device to the realm/domain. This was slightly different from the process on CentOS. You had to have different packages, and instead of entering two simple commands. We had to go into like three or four config files and change information around. However, I did get it all set up and everything functions properly. But I did not need to do this step at all.