## Database Configuration With Galera
* On U1 Configure the basics.
    * Hardwire
    * Assign IP information
    * Create user and change passwords
    * Change hostname
* Install Mariadb-server
* Once Mariadb-server is installed you need to comment out the following line in /etc/mysql/mariadb.conf.d/50-server.cnf
```
bind-address = 127.0.0.1
```
* You then need to modify the following file to look like below, /etc/mysql/mariadb.conf.d/60-galera.cnf
```
wsrep_on = ON
wsrep_provider = /usr/lib/galera/libgalera_smm.so
wsrep_cluster_name = "McHugh Galera Cluster"
wsrep_cluster_address = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format = row
default_storage_engine = InnoDB
innodb_autoinc_lock_mode = 2
wsrep_node_address = "u1"
wsrep_node_name = "10.0.5.201"

# Allow server to accept connections on all interfaces.
bind-address = 0.0.0.0
```
* Once you have done this run the following command:
```
sudo galera_new_cluster
```
* Then start and enable the mariadb service
```
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```
* Assuming this worked repeat all the steps above aside from running **sudo galera_new_cluster** on u2 and u3 with appropriate IP and hostname information.
* After restarting mariadb on each database you should see that running the following command will show another database within the cluster:
```
sudo mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

## HAProxy
* Configuring HAProxy for these databases was near identical to the web servers. The only difference being the port and the IP addresses.

## Tiered Web Application (Query database data from website)
* Configuring the HTML and PHP was done from the following document. However, this did not 100% work for me and I believe it may be due to the redundancy we have configured.
* https://docs.google.com/document/d/1gArWqFUSZyZRDyRowBHr6TBpIJ3BczIhPzryAE01tDc/edit#heading=h.1hcfg3586n70 