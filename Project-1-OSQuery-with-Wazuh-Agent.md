## Purpose
* OSQuery is a tool that allows you to make SQL queries about your device.
* This information can range from system information to simple requests like users.
* OSQuery is a popular service to combine with logging services.
* In our case we will use OSQuery with Wazuh to enhance our logging on WEB01

## Prior to installation
* Due to previous configurations on our network we need to set a firewall rule to allow all traffic through so we can reach the internet to install the needed files.
* The rule needs to be added to DMZ-to-WAN and have the following parameters (We used rule 999):
    * Set the action to accept
    * Set the source ip address to be the web server
* Note WAN-to-DMZ should already have established connections allowed, but add it if needed.
* Aside from firewall configuration we also need to install the yum-utils package.
* Do so by running,
```
yum update && yum install yum-utils
```
* Yum-utils is required for the installation of OSQuery.

## OSQuery Installation
* You can download OSQuery via their website and extracting the contents, or by running the following set of commands,
```
$ curl -L https://pkg.osquery.io/rpm/GPG | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
$ sudo yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
$ sudo yum-config-manager --enable osquery-s3-rpm-repo
$ sudo yum install osquery

```
* Refer to [OSQuery's Download Page](https://osquery.io/downloads/official/5.7.0) for other download options (the above is for RPM Linux).
* This is the last item that we need to download so we can shut down our firewall again by deleting rule 999 or whatever you set the rule as. This needs to be done to secure your network once again.

## Basic OSQuery Configuration
* Once OSQuery has been installed you need to add a config file. We can use the default one provided by making a copy with the proper filename for a OSQuery config file,
```
cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf
```
* DO NOT ENABLE OR START THE OSQUERYD SERVICE. (If you do this then the integration to Wazuh will not work properly)

## Enabling OSQuery for Wazuh
* From your Wazuh Dashboard go to Wazuh -> Settings -> Modules.
* Once in here scroll down and under Threat Detection and Response **enable Osquery**
* This was just enabling the module on the dashboard, now we need to enable it on the agent.
* In "/var/ossec/etc/ossec.conf" you need to edit the OSQuery section to look like the following,
```
  <!-- Osquery integration -->
  <wodle name="osquery">
    <disabled>no</disabled>
    <run_daemon>yes</run_daemon>
    <bin_path>/usr/bin</bin_path>
    <log_path>/var/log/osquery/osqueryd.results.log</log_path>
    <config_path>/etc/osquery/osquery.conf</config_path>
    <add_labels>no</add_labels>
  </wodle>
```
* After this has been updated you can restart the wazuh-agent service and you should then see OSQuery logs appear on Wazuh.