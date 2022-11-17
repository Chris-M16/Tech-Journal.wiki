# Objectives

* Familiarize ourselves with access list rules and the commands associated

## Lab Process

*  **Load up the Packet Trace Activity and Test Connectivity**

    1. After installing the file open it with packet tracer.
    2. The first task was to confirm connectivity across the entire router. Everything should be able to ping everything.

* **Block the 192.168.11.0/24 network from entering (inbound serial 0/0/0) on Router 3 using a Standard ACL**

    1. The first step is to create the standard access list by entering, 'ip access-list standard NAME'. In our lab we named it STND-1
    2. Then this enters you into the standard access list NAME config. In here you set the rules. To deny a certain subnet enter, 'deny NETID WILDCARD_MASK'. For us it was 'deny 192.168.11.0 0.0.0.255'.
    4. After this you need to create a rule to allow all other traffic. Do so by running, 'permit any'.
    5. The order of the rules matters!
    6. We then have to apply this access list to the proper port by entering the config of the appropriate interface and entering, 'ip access-group NAM in/out'. For us it was on serial 0/0/0 and it was an inbound rule so "ip access-group STND-1 in"

* **Block network 192.168.10.0/24 from reaching the Internet**

    1. In this case we used an extended ACL as it allows for more detailed rules to be applied.
    2. First create the extended ACL by running, "IP access-list extended NAME". We used EXTEND-1
    3. Then in the extended ACL NAME config apply the rule. These rules can get complicated but this is a rough outline of what it should be, 'permit/deny protocol source_ip wc_mask dst_ip wc_mask (port)'.
    4. In our case we denied traffic from 192.168.10.0/24 to the internet. The protocol used as IP and we did not need to specify any port. So the command was, 'deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1'. We are allowed to say host and then the IP as opposed to a whole subnet.
    5. Then run 'permit ip any any' to allow all other traffic.
    6. Apply this access list to the proper port just like a standard access list. In our case the command was, 'ip access-group EXTEND-1 out'

* **Extra Challenges**

    1. I opted to do Challenges 1 and 3.
    2. Challenge 1 was to block traffic from the ISP to the file server.
    3. This needed two commands to be added to an extended list. 'deny ip 200.200.200.0 0.0.0.31 host 192.168.20.210' and 'permit ip any host 192.168.20.210'. Since both challenges are on the same interface and are both outbound I had to wait to enter the second command until I finished challenge 3.
    4. Challenge 3 was to only allow web traffic to the web server. To do so I added a rule for any IP using port 80 and port 443 because these are HTTP and HTTPS.
    5. These commands were, 'permit tcp any host 192.168.20.201 eq 443' and 'permit tcp any host 192.168.20.201 eq 80'
    6. After those I ran the last command for challenge 1 as I mentioned previously.
    7. I then applied these to the FastEthernet 0/0 interface as an outbound rule.


## Important Aspects to Remember

* **Standard ACLs**
    * Create the list - ip access-list standard NAME
    * Add rule to list - permit/deny host IP_ADDRESS - or subnet - permit-deny NET_ID WILDCARD_MASK
    * Permit all other functions - permit any
    * Apply to interface - ip access-group NAME in/out

* **Extended ACLs**
    * Create the list - ip access-list extended NAME
    * Add rule to list - permit/deny protocol source_ip wc_mask dst_ip wc_mask (port)
    * Note you do not need to have a port in the command but if you do put it at the end after 'eq' - permit/deny protocol source_ip wc_mask dst_ip wc_mask eq port
    * You can also specify rules for a single host. Instead of using 'NET_ID WILDCARD_MASK' use 'host IP_ADDRESS'
    * The most common protocols that will be used for extended rules are as follows: TCP, IP, and UDP. 
    * To permit all other functions - permit ip any any
    * Apply to interface - ip access-group NAME in/out