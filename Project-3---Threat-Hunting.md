# Introduction

* The goal of this project is to investigate a specific threat actor and their typical tactics, techniques, and procedures (TTPs). The goal is to create detections for these TTPs and confirm or deny the presence of the threat actor. 
* The project requires two different mindsets/approaches. The first is an analyst, they have to emulate the attacker's TTPs and create the rules that will detect them. The second is a cyber security engineer, they have to develop the infrastructure needed for the analyst to create rules. 
* Our group for this project consisted of myself (Christopher McHugh) and Nicholas Jones. I will be taking on the cyber security engineer role and will be creating the infrastructure needed for this project along with emulating the TTPs of our threat actor. Nicholas Jones will be taking on the analyst role and will be working with the emulated TTPs in order to create rules that will detect these vulnerabilities. 

## Threat Actor

* Our group chose to investigate and emulate the PYSA (AKA Mespinoza) threat actor.
* PYSA is a ransomware group known for its targeted attacks against high-profile organizations and demanding large ransom payments in exchange for decrypting the victim's data. They typically exfiltrate this data prior to encrypting it and then they threaten to publicly release the stolen information if the ransom is not paid. 
* PYSA's traditional approach combines various TTPs that are not all that complex. The attack is performed via Powershell scripts that will initially make the machine susceptible by turning off Windows Defender and changing the execution policy. After the machine is more vulnerable the scripts will gather all the files from various default directories on the Windows machine and then zip them up and delete the originals. This zip file will be transferred back to the attacker and it will also be left on the targeted machine but it will be encrypted with a secure RSA encryption algorithm. There will also be a ransomware message left with this encrypted ZIP file that will have information on what the attacker wants and how they want to receive it or be contacted.
* Nick and I plan to look at the following TTPs: 
    * Windows Defender being disabled
        * We chose this TTP as it instantly makes the machine way more vulnerable and it is one of the first steps that the PYSA ransomware group does.
    * Execution Policy being changed
        * We chose this TTP as it is a needed step in order for their attack to work because they need to be able to execute scripts and it is one of the first steps that they do.
    * An application named Chisel 
        * We will look for this application as the PYSA group uses it in order to establish connection and transfer the scripts and the zipped files. The Chisel application is just a tunneling tool but it is notoriously used by the PYSA ransomware group.
    * Using Powershell cmdlets to zip files
        * This specific TTP is very suspicious on Windows. There are various GUI options to ZIP a folder or a group of files and almost every normal user will use one of these. Since the PYSA attack is conducted via Powershell scripts they use the Powershell cmdlet in order to zip the files up. This TTP is not an instant threat but it is a very suspicious action.

## Our Planned Approach

* Nick and I are both comfortable with Elasticsearch and Kibana so we opted to configure a SIEM using this as opposed to using our Wazuh SIEM configured in class. Since our VMs did not have the needed resources we opted to host our own VMs. We needed one Ubuntu VM for our Elasticsearch SIEM and we needed another VM to act as our Windows machine being attacked by PYSA. 
* In order to send logs from the Windows machine to the Elasticsearch SIEM we need to deploy Winlogbeat on the Windows machine along with Sysmon. These two paired together with the right configuration will collect all the information needed in order to create rules that are capable of detecting PYSA's TTPs.

### PYSA Malware Replication
* Nick and I have replicated the PYSA ransomware in SYS320 with Duane Dunston and understand the various aspects of the attack. We will be running various commands from these scripts we have recreated and we will use imitate certain software that the PYSA ransomware group uses. We will not be running the full attack as this would require more configuration and another Windows machine.

# Configuring Everything

## Creating Virtual Machines
* Before creating the Virtual Machines we had to install VMWare Workstation Pro and provide a valid license.
* Once this was set up we were able to create VMs. 
* To create VMs we need to download ISOs off the web. To get a Ubuntu ISO you can browse to Ubuntu's download page and select your desired version, this is linked [here](https://ubuntu.com/download/desktop) as well. To get a Windows ISO you can search for Windows 10 ISOs online, we got ours off of Microsoft's Software Download page which can be found [here](https://www.microsoft.com/en-us/software-download/windows10).
* Once these ISOs are installed you go onto VMWare Workstation Pro and create a new virtual machine and fill out the information as needed. The only important aspects to fill out are the resources allocated to the VM. It is important to provide enough storage (we used 20 GB). If you find your VM is running too slow then you can add more RAM and Processors but you should be fine with the defaults.
* Another important note is to configure these VMs with bridged network adapters so that they get unique IP addresses and can access the internet and can communicate with one another.
* Once all of this has been set up and it is confirmed that they can communicate with each other and the internet you can move on to configuring Elasticsearch.

## Elasticsearch
* The following documentation on configuring Elasticsearch comes from the following [website](https://episyche.com/blog/how-to-configure-elasticsearch-and-kibana-setup). (we skipped step 1 of this website's documentation as it was not needed.)
* We configured Elasticsearch on our Ubuntu Machine and all of the contents in this section will refer to the Ubuntu machine unless stated otherwise.
* The first step is to import the PGP key. This can be done by running the following command:
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
```
* The next step is to install the APT repo. To do this run the following:
```
sudo apt-get install apt-transport-https
```
```
echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/8.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-8.x.list
```
* Once this is installed we can update apt-get and install elasticsearch with the following command:
```
sudo apt-get update && sudo apt-get install elasticsearch
```
* When elasticsearch is done installing it will output something with a header that says **Security autoconfiguration information**. Take a screenshot or copy this output as it provides you with the superuser password and you need this to access elasticsearch.
* Once elasticsearch is installed we can start the service and enable it with the following commands:
```
systemctl enable elasticsearch.service
```
```
systemctl start elasticsearch.service
```
* You should now be able to browse to https://localhost:9200 on the Ubuntu machine and you will be prompted with a login window. You should be able to enter the username and password of the superuser and see information about elasticsearch.
* The next step is to configure elasticsearch in order to access it publicly. To do this you need to edit elasticsearch.yml and update the following lines to look like the ones below:
    * network.host: 0.0.0.0
    * http.port: 9200
* Once those two lines have been updated you can restart the elasticsearch service and it will now be publicly accessible. You can determine if this worked by browsing to elasticsearch using the IP address of the Ubuntu machine using https and port 9200.

## Kibana
* The following documentation on configuring Kibana comes from the following [website](https://episyche.com/blog/how-to-configure-elasticsearch-and-kibana-setup).
* We configured Kibana on our Ubuntu Machine and all of the contents in this section will refer to the Ubuntu machine unless stated otherwise.
* To install kibana run the following command:
```
sudo apt-get update && sudo apt-get install kibana
```
* Once Kibana is installed we will run the following commands to start and enable the service:
```
systemctl start kibana.service
systemctl enable kibana.service
```
* Once Kibana has been started we need to modify two lines in its config file (kibana.yml) to match those below:
    * server.host : "0.0.0.0"
    * server.port : 5601
* Once these have been updated you need to restart the service
* Once the service has been restarted you should be able to browse to HTTP://localhost:5601 or you can use the IP address of the Ubuntu machine as opposed to localhost. 
* When directed to this page you should see a box requesting an enrollment token. To get this enrollment token you need to use the following command in the /usr/share/elasticsearch directory:
```
bin/elasticsearch-create-enrollment-token -s kibana
``` 
* Copy the token that is generated and paste it into the prompt on the kibana interface in your web browser. Once this is entered kibana will prompt you for a verification code. To get this verification code you need to be in the /usr/share/kibana directory and then run the following command:
```
bin/kibana-verification-code
```
* Once you get this verification code enter it into the kibana interface. You should now have kibana and elasticsearch configured with each other and should now be able to log in as the superuser given the credentials from the elasticsearch configuration.

## Winlogbeat
* We configured Winlogbeat on our Windows Machine and all of the contents in this section will refer to the Windows machine unless stated otherwise.
* The first step in configuring Winlogbeat is to install it from Elastic's webpage, this can be found [here](https://www.elastic.co/downloads/beats/winlogbeat). 
* Once Winlogbeat is installed you need to unzip its contents to C:\Program Files\Winlogbeat.
* Once this has been done you need to update the winlogbeat.yml file to contain the following:
```
output.elasticsearch:   
  hosts: ["https://ELASTICSEARCH_IP_ADDRESS:9200"]   
  username: "elastic"   
  password: "SUPERUSER_PASSWORD"  
  ssl:
      enabled: true
      ca_trusted_fingerprint:  "YOUR_FINGERPRINT"
```
* This will connect your winlogbeat to your elasticsearch and will send logs to elasticsearch that can be viewed via kibana.
* In order to confirm that your config works and in order to set it up run the following command from the Winlogbeat directory:
```
./winlogbeat setup
```
* If that command works properly then you should be able to start the Winlogbeat service and it should startup automatically.
* Winlogbeat can be configured with various other tools and in various ways to collect more information and in general allows for more customization.

## Sysmon
* We opted to add Sysmon to our Windows machine in order to collect more information for wingbeat to ship to elasticsearch. To install sysmon access Microsofts download for Sysmon which can be found [here](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon).
* Once this is installed you need to extract its contents to C:\Program Files\Sysmon.
* Once this is done open Powershell in this directory and run the following:
```
.\sysmon.exe -i -accepteula -l -n
```
* Since Winlogbeat is already configured everything should work after restarting it.

## Rule Creation
* We created several rules based on the TTPs of the PYSA Ransomware group.
* We used Kibana and ElasticSearch tools such as KQL and EQL query languages.
* By studying and understanding the type of activity and associating logs received, we created 4 rules in which to hunt for the specific TTPs of the PYSA Ransomware group.
* Listed below are the rules we have implemented. Each rule is set to run every 2 minutes with a lookback time of 1 minute.

### Execution Policy Modified
* Set-ExecutionPolicy cmdlet sets the PowerShell execution policies for Windows computers. This cmdlet is a standard adversarial tool of the Pysa ransomware group. The rule we created operates on Kibana Query Language, with a query that focuses on the process.command_line indexed field. This query is as follows:
```
process.command_line: "*powershell.exe*" and process.command_line : "*ExecutionPolicy*"
```

### Windows Defender 
* Microsoft Defender, commonly known as windows defender, may be disabled or tampered with, in an attempt to evade detection and conceal malicious behavior. This is also a common TTP of the PYSA Ransomware group. This rule operates on Kibana Query Language and focuses on process names that are directly related to that of Windows Defender. This query is as follows: 
```
process.name: "MpCmdRun.exe" and process.command_line : "*GetDeviceTicket*" or process.name: "NisSrv.exe" 
```

### .zip file created via PowerShell.
* This rule is set to detect the creation of a zip file with the use of PowerShell. The creation of a ZIP file via Powershell is very suspicious due to there being various GUI options to ZIP a folder or a group of files and almost every normal user will use one of these. Since the PYSA attack is conducted via Powershell scripts they use the Powershell cmdlet in order to zip the files up. This TTP is not an instant threat but it is a very suspicious action. This query is as follows: 
```
powershell.command.type: "Cmdlet" and powershell.command.name : "Add-Type" and powershell.command.invocation_details.value : "System.IO.Compression"
```

### Chisel.exe executed
Chisel.exe is the application used by PYSA to establish a connection and transfer scripts and zipped files between machines. The Chisel application is just a tunneling tool but it is notoriously used by the PYSA ransomware group. The query is as follows: 
```
process.name : Chisel.exe
```