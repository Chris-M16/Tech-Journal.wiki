<details>
<summary>Click to view Final Project Lab - Part 1</summary>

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

* Allocate a new Elastic IP
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/24f3769c-cf17-4d3c-a7df-1d6bc57109cc)

* Create a NAT Gateway and associate with Public Subnet
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/e3d2982a-9cc2-4d86-98c4-2fda1fafb8a5)

* Create two Route tables, one for Public and one for Private. Associate both with final VPC.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/8cd9fa4c-66dd-4397-b325-8344b083115c)

* Associate the corresponding Route Table with each Subnet
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/e0e8a69c-f54f-4a66-bf56-0cd05556f316)

* Configure Routing for Private Subnet
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/e560cb8c-efdb-40c2-b4d4-7075a8419973)

* Configure Routing for Public Subnet
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/a8185ce8-6ee3-42c2-a27c-015e37881b79)

* Created and Configured the following EC2 instances (use Ubuntu for Web and MySQL):
    * final-Web (Final VPC, Final Public Subnet, auto-assign public IP)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/f165eac1-1f18-4acc-8fd8-eabeafa28c86)

    * final-Jumpbox (Final VPC, Final Public Subnet, auto-assign public IP)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/6bf302ee-995f-428b-bfce-14378aeb7905)

    * final-MySQL (Final VPC, Final Private Subnet, disable auto-assign public IP)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/6bcc5c87-8729-478e-b744-64b3a5d91f81)

* Configured Security Groups and Updated the Security Group on the EC2 instances previously Created to use these new ones
    * Public Subnet:
        * final-Web's Security Group:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/f2e42b1d-7f5f-40ef-9af4-cb03a3879799)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/3ccefb44-2fad-410a-bb98-294e0d5f15d5)

        * final-Jumpbox's Security Group:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/451614bf-05be-4aec-b013-cb322e2eb1b9)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/56f1831f-e33c-4faa-954d-cdfbf0730ca8)

    * Private Subnet:
        * final-MySQL's Security Group:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/75b8c9f4-27b6-4922-8689-6859317af072)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/e608796a-18c6-4f2e-a50d-111483973eef)

* Associate Elastic IPs to Web instance and Jumpbox Instance
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/df9295c3-14c5-4f0f-915e-fcf9fb040d11)


### Configuring LAMP Stack
* On the MySQL Ubuntu instance:
    * Run the following to install MySQL
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install mariadb-server
```


* Configure MySQL Server by running the following (may need to set the root users password before moving forward):

```
mysql -u root -p
```

```
CREATE DATABASE wordpress;
CREATE USER wordpressuser@<private_ip_to_Web_server> IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@<private_ip_to_Web_server>;
FLUSH PRIVILEGES;
exit
```


* Find the line in the following file that says bind-address and set it to 0.0.0.0 /etc/mysql/mysql.conf.d/mysqld.cnf

* On the Web Ubuntu Server:
    * Run the following commands to install all the packages needed:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install apache2
sudo systemctl enable apache2
sudo systemctl start apache2
sudo apt-get install php
sudo apt-get install php-gd
sudo apt-get install php-mysqlnd
sudo apt-get install mariadb-client
```


* Run the following to install Wordpress:
```
wget http://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
sudo rsync -avP ~/wordpress/ /var/www/html/
sudo mkdir /var/www/html/wp-content/uploads
sudo chown -R www-data:www-data /var/www/html/*
cd /var/www/html
cp wp-config-sample.php wp-config.php
```

* Edit wp-config.php to have the appropriate information that was configured on the mysql server (DB_NAME,DB_USER,DB_PASSWORD,DB_HOST)

```
/** The name of the database for WordPress */
define( 'DB_NAME', 'wordpress' );

/** Database username */
define( 'DB_USER', 'wordpressuser' );

/** Database password */
define( 'DB_PASSWORD', 'XXXXXXXX' );

/** Database hostname */
define( 'DB_HOST', '<private_ip_of_MySQL_Server>' );
```
* Delete the index.html file so Wordpress takes proper control. 
```
rm /var/www/html/index.html
rm /usr/share/apache2/default-ste/index.html
```
* Restart Apache and everything should work
```
sudo systemctl restart apache2
```

* Finish the setup in a browser by browsing to the Web instances public IP.
</details>

<details>
<summary>Click to view Final Project Lab - Part 2</summary>

# Final Project Lab - Part 2
**Objective:** Enhance monitoring, auditing, and security in your environment with CloudWatch, CloudTrail and TLS

## Requirements
*CloudWatch for Instance Metrics
    * Detailed monitoring for Web and DB instances
    * Basic Monitoring for JumpBox
* CloudWatch Alarms
    * Set CloudWatch Alarms for instance thresholds
* CloudTrail for AWS auditing
    * Configure Cloudtrail to audit Management and Insight Events
    * Log CloudTrail to CloudWatch

## Steps:
* Configure CloudWatch for Instance Monitoring
    * Lab 9-1 is a good resource
    * Configure CloudWatch for Instance Metrics:
        * Detailed monitoring for Web and DB instances
        * Basic Monitoring for JumpBox
    * Research and configure useful CloudWatch Alarms.  
        * Create 3 potentially useful alarms.  For example, CPU Utilization over a certain threshold, EBS volume usage, Network stats.
    * Collect Screenshots from CloudWatch dashboard showing metrics
    * Collect Screenshots showing the configured alarms (you do not need to generate an alarm - but they should be configured)
        * For example, you can have an alarm for CPUUtilization over 70% - but do not need to force your instance into an alarm state
* Configure CloudTrail for AWS auditing
    * Lab 12-1 will be a good resource
    * Configure Cloudtrail to audit Management and Insight Events
    * (Don't enable Logging of  CloudTrail to CloudWatch)
    * Collect Screenshots showing CloudTrail auditing events in in the S3 bucket files and explain what the log entries mean

## Configuration Steps
* Enabling Detailed Monitoring on Web and DB using the following steps:
    * In the EC2 Console navigation pane, choose Instances.

    * Select your instance and choose Actions, Monitor and Troubleshoot, Manage detailed monitoring.

    * On the Detailed monitoring detail page, for Detailed monitoring, select the Enable check box.

    * Choose Save.


* Creating Alarms
    * Select the instance and choose Actions, Monitoring and Troubleshoot, Manage CloudWatch alarms.

    * On the Manage CloudWatch alarms detail page configure the Alarm

    * The following shows the configuration used for my three alarms. I created an alarm for each instance with the same settings.

        * High CPU
            * Average CPUUtilization >= 85%
        * High Network Out
            * Average Network Out >= 600000 bytes
        * High Network In
            * Average Network In >= 1000000 bytes

* The following screenshot shows the CloudWatch Dashboard Metrics for all of the mentioned Thresholds above and for each instance.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/ae742154-d1f9-423e-9f90-7c2c299563b1)

* The following is a screenshot of each of my instances with the above rules:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/cbf87e7a-c9c2-4683-8eb6-b8facbeff116)

* To configure CloudTrail, enter a name, create a new bucket, disable log file SSE-KMS encryption, add a unique tag to help with future searches, Choose log events, event type (management and insight events), management (read and write), insights (API call rate and API error rate).
* The following screenshot shows CloudTrail outputting logs to the S3 bucket it created.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/d0dc3804-2e1a-4e47-b678-a6c010811729)

* The following screenshot shows one of the entries being stored in the S3 bucket.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/90e41c37-7d96-4a41-acbb-e6491645f1cc)

* The logs in the above screenshot are from various AWS API calls being made by different services or users within the AWS environment. This specific file contains a variety of events taking various actions within the AWS environment. Some of these access S3 bucket configurations, manage CloudTrail settings, and query metrics and logs. Each of these events provides details about the user identity, request parameters, and additional event data, facilitating auditing and troubleshooting efforts.

</details>

<details>
<summary> Click to view Screenshots for Submission </summary>

## Submission
### Part 1
* Screenshot of working application
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/8b4d2b4c-fd5a-4a83-8314-2652b24c5393)

* Web Server (pub subnet) - successful netcat to Database Server on tcp/3306

![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/55f90a1d-575a-4629-aa8a-e817e2728a5f)

* Jump Box (pub subnet) - Unsuccessful netcat to Database server on tcp/3306 (screenshot shows 22 (ssh) working as well)

![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/a5c13203-7aae-48db-ab56-4217d4ad4559)

* Jump box to database server - successful ssh

![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/828545c1-d6de-4612-9a70-51f02f299a97)

* Web server to Database server - unsuccessful ssh

![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/33d313f4-8e7a-4d99-b351-34d0a52f3dad)

**screenshots of security groups**
* final-Web's Security Group:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/f2e42b1d-7f5f-40ef-9af4-cb03a3879799)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/3ccefb44-2fad-410a-bb98-294e0d5f15d5)

* final-Jumpbox's Security Group:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/451614bf-05be-4aec-b013-cb322e2eb1b9)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/56f1831f-e33c-4faa-954d-cdfbf0730ca8)

* final-MySQL's Security Group:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/75b8c9f4-27b6-4922-8689-6859317af072)
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/e608796a-18c6-4f2e-a50d-111483973eef)

## Part 2
* The following screenshot shows the CloudWatch Dashboard Metrics for all of the mentioned Thresholds above and for each instance.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/ae742154-d1f9-423e-9f90-7c2c299563b1)

* The following is a screenshot of each of my Alarms:
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/cbf87e7a-c9c2-4683-8eb6-b8facbeff116)

* The following screenshot shows CloudTrail outputting logs to the S3 bucket it created.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/d0dc3804-2e1a-4e47-b678-a6c010811729)

* The following screenshot shows one of the entries being stored in the S3 bucket.
![image](https://github.com/Chris-M16/Tech-Journal/assets/71295173/90e41c37-7d96-4a41-acbb-e6491645f1cc)


* Artifact logs explanation:
    * The logs in the above screenshot are from various AWS API calls being made by different services or users within the AWS environment. This specific file contains a variety of events taking various actions within the AWS environment. Some of these access S3 bucket configurations, manage CloudTrail settings, and query metrics and logs. Each of these events provides details about the user identity, request parameters, and additional event data, facilitating auditing and troubleshooting efforts.
</details>