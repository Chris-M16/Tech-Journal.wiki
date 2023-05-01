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

## Kibana

## Winlogbeat

## Sysmon

## Rule Creation