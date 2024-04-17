# Final Project Lab - Part 1
**Objectives:** Build a LAMP Stack in which the Database (MySQL) is on a separate server on a private subnet from the web server

## Requirements:

* Using a new (non-default VPC) with 2 subnets 
* Apache and PHP running on a free-tier EC2 Instance in the "public" subnet
* An EC2 SSH Jumpbox in the public subnet (used to SSH to other servers)
* A NAT Gateway in the Public Subnet (not pictured) 
* An EC2 MySQL server running on free-tier EC2 instance in the private subnet
* Security Groups:
    * Public Subnet
        * HTTP allowed from Internet only to EC2-Web
        * SSH allowed from Internet only to EC2-Jumpbox
    * Private Subnet
        * SSH only allowed from EC2-Jumpbox to EC2-MySQL


## Steps:

1. Pre-lab: Once you have completed the prior labs.  You should stop and terminate any existing EC2 instances
    * This will limit any additional charges to your AWS Educate account
    * Also, will clean up your console for the Final Lab
2. Set up Documentation journal
    * Use GitHub wiki like other Tech Journals - or
    * Google doc
    *  Record your configuration steps
3. Configure Networking (VPC, Elastic IPs, Gateway, Routing)
    * Collect Screenshots from VPC Console of VPC, Subnets, Gateway, Elastic IPs
4. Create Instances
    * Screenshot of Instance data from EC2 console
5. Configure security groups
    * Screenshot of security groups from EC2 Console
6. NOTE: Also add a NAT-Gateway Instance in your Public Subnet
    * Revisit Lab 11-1!
    * Configure the routing table for Private Subnet to route Internet traffic through the NAT Gateway (this will allow your private systems to connect outbound for repos and updates)
7. Configure EC2-Web and EC2-MySQL as a LAMP Stack (can find lots of simple config guides online)
    * Folks have had success with this guide (thanks Nick R.): [https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7Links to an external site.](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7) 
        * Just make sure to set up MySql on the DB instance - and update the Word Press config to point to a remote DB instead of localhost
    * Screenshot of working application
    * Alternatively: You can take the following screenshots
        * Web Server (pub subnet) - successful netcat to Database Server on tcp/3306
        * Jump Box (pub subnet) - Unsuccessful netcat to Database server on tcp/3306
        * Jump box to database server - successful ssh
        * Web server to Database server - unsuccessful ssh
        * (screenshots of security groups and or NACLs should show that the rules are correct)

## Configuration Steps
* Create VPC Only with IP CIDR 10.10.0.0/16
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/968df348-fa44-4599-ab71-a8fc29732a38)

* Create a Public Subnet with IP 10.10.10.0/24 and a Private Subnet 10.10.15.0/24
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/23ecd254-ba20-475f-959a-17ffe75361d6)

* Create an Internet Gateway, and attach it to VPC.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/10cac5ee-c0e0-4513-8618-64b17d53a584)

* 


## Submission

