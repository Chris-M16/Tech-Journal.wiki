# Objectives

*  Create file shares
*  Create a Namespace
*  Get familiar with File Shares and other components associated with them

## Lab Process

*  **Prerequisites**

    1. We were given two new server core 2019 VMs and we had to configure them. This is the exact same process used for any server device. Just use sconfig and it will allow you to set up all the configurations needed. The IP address can be whatever you please as long as it is not being used for any other machine.


*  **Initial File Server and folder setup**

    1. On mgmt install the file server role on both DFS1 and DFS2 (the new machines).
    2. Use computer management on each of these servers to create a new share named after them (on DFS1 name it dfs1). Make the folder path 'C:\dfs1'. Set the folders permissions to allow Domain Admins full access & others read-only access.
    3. On WKS using our ad admin account perform the following two commands with the proper substitution of dfs1 and dfs2. Command 1, 'dir \\dfs1-yourname\dfs1\', Command 2, 'echo "TESTFILE DFS1" > \\dfs1-yourname\dfs1\dfs1.txt'. After this, you should be able to cat the file and see the text appended.


*  **Installing DFS**

    1. Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01.
    2. Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01
    3. Add DFS Replication server role to both DFS1 and DFS2. Open the DFS Management Console under file & storage services on MGMT01.


*  **Configure DFS Namespace**

    1. Through DFS manager on mgmt create a new namespace.
    2. This namespace should be called, 'dfsshare', editing permissions should be set to 'allow all users read & write', and the local path should be, 'C:\DFSRoots\dfsshare'. Create this as a domain-based DFS namespace.


*  **Creating a folder in DFS Namespace**

    1. 


*  ****

    1. 


## Issues/Challenging Aspects


* 
