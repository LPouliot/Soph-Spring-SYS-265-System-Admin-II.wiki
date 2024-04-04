# SYS265-Lab08 / File Services Lab: DFS

## [Google Lab](https://docs.google.com/document/d/1ubfc4_LOCwdsZpRqUe-P_yg_WpItIh8FccptsN8b66I/edit#heading=h.dvfyng5klobn)

***

# `Lab | File Services Lab: DFS`

## `Don't forget to add the VM to LAN and set a Snapshot!`

***

## `Prerequisites:` 

There are two new Server Core 2019 VMs in your environment. So, you know what that means: provision them, joined to the AD Domain, and managed via MGMT01. You may pick your own available LAN-based IP addresses for these systems, from .25 down. And as always, parse through the lab thoroughly. 

## `Troubleshooting`

I thought it was a good idea to log out of my /administrator account but the password I always used suddenly stopped working when I tried to log back in. 

To change the password (even though It has been working until now) can be found [here](https://answers.microsoft.com/en-us/windowserver/forum/all/i-need-to-recover-or-reset-the-administrator/cc58bd18-d1e0-4730-8508-4d4a326c8945)


## `Networking`

dfs01 -  10.0.5.20

dfs02 -  10.0.5.21

## `dfs01 setup`

### Needed Items:

* Ip Addr - 10.0.5.20
* Netmask - 255.255.255.0
* Gateway - 10.0.5.2
* DNS Server - 10.0.5.5
* Domain - lily.local
* Computer Name - dfs01-lily
* Administrator has a new password 
* Add it to the DNS server

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0f2b5633-2430-4a03-a6f9-e0243901cd32)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4a89c0f7-e42e-43e9-a531-9c1e4d313a53)

Pass = The G and ( one 


### Configuration Steps
* Used [Lab-01](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9001) for steps 

```
sconfig
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/25dd26ef-fc88-44c8-9566-38eb1e4f26f0)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/cba9257e-1c40-40fc-9fbe-986ab71f2767)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/602e0ac0-4d2f-4a62-88f7-a197b4030ad4)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c83abfa6-4748-4d28-8107-75225a8421f7)

### Entering the lily.local Domain, Don't have to change the name before restarting as the name was already changed 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8d255b87-06c2-4dca-98fc-960d4ba31993)


## `dfs02 setup`

### Needed Items:

* Ip Addr - 10.0.5.21
* Netmask - 255.255.255.0
* Gateway - 10.0.5.2
* DNS Server - 10.0.5.5
* Domain - lily.local
* Computer Name - dfs01-lily
* Administrator has a new password 
* Add it to the DNS server


![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/9225a385-925c-4458-ac5b-0e37cac980fa)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/46887054-92e4-4b2d-8e66-1e8f3a1478ec)

Pass = The G and ( one 

### Configuration Steps
* Used [Lab-01](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9001) for steps 

```
sconfig
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/1a530a01-2d31-4329-b130-0b7bbb6986dc)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b51d79aa-8a4c-48d1-9f1d-324fbed228de)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/7cf498a3-2a6e-4106-82c0-a24e46d9bf17)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/490767bc-9df6-4607-8cbf-2ff16c2645a4)

### Entering the lily.local Domain, Don't have to change the name before restarting as the name was already changed 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8d255b87-06c2-4dca-98fc-960d4ba31993)


## `Adding both VMs to Server Manager in Mgmt01`

Server Manager > All Servers > Manage > Add Servers 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/201e02da-1ab4-4782-be2c-e07a9102ffda)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a3a3c39a-14e1-47ac-b773-787033bf4d77)

## `File Server Role`

Make sure to install the file server role on both DFS1 and DFS2.

For both Dfs01 and Dfs02:
* Left-click on VM in All Servers > Add Roles and Features

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b72bb02e-e6c1-4930-b4aa-a5a6b2f23b05)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/70b6379f-5cf6-43ce-9015-0b2c0d5455ad)

## `Troubleshooting`

I kept getting this error below whenever I tried to enter computer management through DFS01 or DFS02 in Server Manager 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/871016ec-f6d7-41f8-b484-db820edb6584)

I found a walkthrough online for the error and followed **Method 2 in Reason 3** 
* Link can be found [here](https://www.wintips.org/fix-computer-cannot-be-connected-you-must-enable-com-network-access-in-windows-firewall/#method-2)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/be789c52-9336-4c1d-b909-d74bce690550)

**Double click > enable > OK**

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/198461d5-536a-4fba-b057-129abd3f6220)

**CMD as Administrator** 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c2839f97-1312-48f9-a7c5-daa7e1a9b454)


## `Create 2 shared folders`

Via Computer Management on **DFS1**, create a new Share named ‘dfs1’ with a folder path of C:\dfs1 which allows Domain Admins full access & others read-only access.

Server Manager > Right click dfs01 VM > Computer management > Shared folders > right click Shares > New Share

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5b418882-89d4-412d-a83c-3a5802274a59)

### For dfs01-lily 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ff55c58e-8cd2-4963-aa4d-ad9dc55eca34)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/73abdf0a-a6a2-4a3b-be85-abde01586ad2)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ad3ec285-0dd9-43c9-8af2-cbc2f9c89a9c)


### For dfs02-lily

Server Manager > Right click dfs02 VM > Computer management > Shared folders > right click Shares > New Share

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/7f3618d4-20cb-44d2-9813-f18a4d1efe92)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f284fe5c-6964-469d-a00e-4ea0d356779f)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f62f4e9e-2c75-4148-8118-273c4577b180)


On WKS01 under your AD named-adm account, you should be able to access the two new shares. Create a file in each similar to that shown below.
* Log into lily.pouliot-adm account 
* Name of directory 1 - `\\dfs01-lily.lily.local\dfs1`
* Name of directory 2 - `\\dfs02-lily.lily.local\dfs2`

## `Deliverable 1. Screenshot showing WKS01 accessing two new shares and files as above alternatively you can show GUI screenshots.` 
* I had to redo it so that's why it's showing the directory and what's already inside of it

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5cb4cab3-64d8-4cee-945b-ca7bc6b5f53d)


## `Install DFS`

### Install DFS Management Tools feature as a Remote Server Admin tool for file services on **MGMT01**. 

### Add the two server roles DFS Namespace and DFS Replication for file and storage services on **MGMT01**. 

Server Manager > Add Roles and Features > Server Roles > File and Storage Services > File and iSCSI Services > DFS Replication and DFS Namespace

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/da523cea-d0d0-42c4-b739-d96e87afbb64)

For Features > Remote Server Administration Tools > Role Administration Tools > File Services Tools > DFS Management Tools

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/d7da0fb4-145c-4a86-98dd-18235d13dbcb)


### Add DFS Replication server role to both **DFS1 and DFS2**.

Server Manager > Add Roles and Features > Server Roles > File and Storage Services > File and iSCSI Services > DFS Replication

FOR BOTH DFS01 AND 02

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/706e06e7-403e-469b-a874-520dc8e4715f)


### Open the DFS Management Console under file & storage services on MGMT01.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/3efb62ec-d7cb-48a3-8a4e-53f3f0f6d9ff)


## `Configure DFS Namespace`

### Create a new DFS Namespace on MGMT01, making it a namespace server.

### Name the namespace “dfsshare”, editing the share permissions to allow all users read & write to a local path of C:\DFSRoots\dfshare for a domain-based namespace. See screenshot below.

Namespaces > New Namespace > all users have read and write permissions

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/caf8942d-2579-48dd-85ad-319773c00fbc)

In edit settings

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ee5a1229-8ff3-4d67-af54-9d69690a385c)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0773b489-fe8f-43ec-9a63-d72759ab9c13)


![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/29c077a7-d845-4928-8569-0417ee747aa2)


## `Deliverable 2. Screenshot showing your domain-based DFS namespace with MGMT01 as a nameserver`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4f7f3a79-bc6a-498c-8350-576bf16546b3)


## `Creating a folder in the DFS Namespace`

### Create a new folder in your DFS Namespace called “SYS265”, and add Folder Targets from DFS1 and DFS2.

Right-click new namespace > New Folder 
* Name of directory 1 - `\\dfs01-lily.lily.local\dfs1`
* Name of directory 2 - `\\dfs02-lily.lily.local\dfs2`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5c9eb473-3eb8-40e4-877d-f216969187cf)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ca0a9de0-3d80-4c38-9f79-2aed757eff40)


### Yes, you will want to create a replication group to sync the folder targets. 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ab998b41-4132-4570-8b6b-1c07f88139c1)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5a05b918-d1bc-4c09-b494-c4995fbccf5f)


### Which then prompts to create a Replicate Folder for DFS Replication:

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/43b90bbf-82e8-42f3-aa19-c718acb4820d)

### Make certain to add both DFS1 & DFS2 to the DFS Replication Group:

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0bc430c5-b757-4eb5-8000-0a5097f38d24)

### DFS01 is Primary Member

### Please read the part re: primary member. Now, read it again and then write that down on your arm for good luck.
* DFS01-LILY

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e6a2c11a-20bc-4c41-a3f1-8b8195f5ff19)

### Full Mesh with default settings to connect all DFS parties involved.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/188f1917-3284-4e59-b547-db7770526362)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8d58a461-63b7-4f9f-acd4-c793dfd195f4)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/d31e45df-19f5-4dd3-a1f0-dcc8072c20a1)


### All things in life should be green with checkmarks:

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c715008f-a8e9-480a-be45-8874aab2c53e)


### Back on **WKS01**, you should be able to access the test file three ways: DFS1’s share, DFS2’s share, and via the new SYS265 DFS share:
* Nothing is showing up because there are no files in there, I deleted the ones from the last deliverable 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0ce07737-060c-4ff0-802b-c294b04881bd)

### Create dfs-share1.txt on \\your name.local\dfs share\SYS265
* Done in the deliverable 

***

## `Deliverable 3. Screenshot of WKS01 showing creation and access to dfs-share1.txt using three shared paths: DFS1’s share, DFS2’s share, and via the new DFS share.`
* Name of share - \\lily.local\dfsshare\sys265
* Name of directory 1 - `\\dfs01-lily.lily.local\dfs1`
* Name of directory 2 - `\\dfs02-lily.lily.local\dfs2`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/bb84e676-6e9a-4538-aad8-467f7773adf9)


*** 

## `Time to Break Things`

### Disable the network adapter in DFS1. Then on WKS01, attempt to access the same 3 shares through file explorer or powershell:
* In Server Manager > All servers > right click DFS01-Lily for Computer Management > Shares
* Click on dfs1 and stop sharing

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8ba291b3-94a8-4c30-aa29-fe408c8495a9)

***

## `Deliverable 4. Screenshot showing DFS1 down while DFS2’s share and the DFS share available.` 
* Name of share - \\lily.local\dfsshare\sys265
* Name of directory 1 - `\\dfs01-lily.lily.local\dfs1`
* Name of directory 2 - `\\dfs02-lily.lily.local\dfs2`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4c1dc2ab-e10d-48fa-8329-7eaa2a091323)

***

## `Deliverable 5.`  

### A) Explain briefly why DFS1’s local share is down and DFS2’s share & the DFS share are online? 
* When looking at my DFS share, deleting one of the independent folder targets (DFS1) isn't going to delete the namespace itself. When it comes to DFS, it works against fault tolerance, which is when I accidentally delete one of the folder targets, that's why my DFS2 is still reachable. Namespace resolution is also helpful as it directs a user to an available folder target. If one is down, then there is another folder users can be directed to. 
* [Fault Tolerance](https://www.fortinet.com/resources/cyberglossary/fault-tolerance)
* [Namespace Resolution](https://www.techtarget.com/searchnetworking/tip/The-role-of-name-resolution-in-networking)

### B) Also briefly explain why when the dfs share is initially assessed that only one of your test files appears?   
* There are a few reasons why only one test file could appear. For the example done in this lab, I manually deleted the dfs1 share and showed that DFS could no longer display the files inside. A different example could be focused on the cache, where the DFS may have stored information about shared files and structures but is not up to date with any changes, which can lead to inconsistencies. Another example could be permissions, as my lily.pouliot-adm user could have not had permission to access certain shared files or the share was not configured properly and did not allow permission with users that need to access the folders. 
* [Server-Side Caching vs. Client-Side Caching](https://edgemesh.com/blog/difference-between-server-side-caching-and-client-side-caching-and-which-is-good-for-your-website)


***

## `Conduct the following tests.`

### With DFS1 still down, add a file to \\dfs2\dfs2 called dfs2-test2.txt

### Re-run the ls test above on both \\dfs2\dfs2 and on \\yourname.local\dfsshare\sys265

### Reconnect DFS1 and do the ls test on \\dfs1\dfs1
* Hang out for a bit before running the ls test 

***

## `Deliverable 6.  Provide a screenshot that illustrates this test`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/639ab800-7e94-4161-b83a-c846ad4001d3)




