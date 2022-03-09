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

    1. Inside the namespace to the right you want to click 'Create a new folder'.
    2. Name this folder 'SYS265' and add the following to the folder targets, '\\dfs1-chris\dfs1' & '\\dfs2-chris\dfs2'.
    3. Answer Yes to the prompt regarding Replication.
    4. All the information should be accurate. When prompted with Primary member select 'DFS1-yourname'.
    5. Leave 'Full Mesh' selected.
    6. Everything should return green checks at the end.
    7. These should now all be accessible via your workstation. Aside from this we just tested how the shares worked. The most important test was modifying a share while one share was offline and then turning the share back on. This resulted in that share updating even though it was completely offline.


## Issues/Challenging Aspects


* For whatever odd reason when creating the Namespace server my computer kept returning an error code saying it was unable to query something and the RPC server is unavailable. No matter what I, my professor, or anyone else tried it would not fix it. I rebuilt the environment on my own device and it worked perfectly. I presume it has to do with something between ad and mgmt. 
