# SYS265-Lab08 / File Services Lab: DFS

## [Google Lab](https://docs.google.com/document/d/1ubfc4_LOCwdsZpRqUe-P_yg_WpItIh8FccptsN8b66I/edit#heading=h.dvfyng5klobn)

***

# `Lab | File Services Lab: DFS`

## `Don't forget to add the VM to LAN and set a Snapshot!`

***

## `Prerequisites:` 

There are two new Server Core 2019 VMs in your environment. So, you know what that means: provision them, joined to the AD Domain, and managed via MGMT01. You may pick your own available LAN-based IP addresses for these systems, from .25 down. And as always, parse through the lab thoroughly. 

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

### Troubleshooting with trying to let the VM into the lily.local domain

Solution for finding a domain user, using the `lily.pouliot-adm account` from Mgmt01-lily seemed to work and allowed dfs01-lily to enter the lily.local domain

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4c99dd6d-c905-4ddb-9b1e-93c951a3afb5)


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

### Troubleshooting with trying to let the VM into the lily.local domain

Solution for finding a domain user, using the `lily.pouliot-adm account` from Mgmt01-lily seemed to work and allowed dfs01-lily to enter the lily.local domain

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b7f60609-bebe-4f61-b418-4349fd0bf26d)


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


## `Create 2 shared folders`

Via Computer Management on DFS1, create a new Share named ‘dfs1’ with a folder path of C:\dfs1 which allows Domain Admins full access & others read-only access.

Computer management > Shared folders > right click Shares > New Share

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5b418882-89d4-412d-a83c-3a5802274a59)

### For dfs01-lily 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/9374afe1-e07c-4b6f-83d4-b8e084779d47)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/be466266-8991-444e-b3c6-818c7c066638)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ad3ec285-0dd9-43c9-8af2-cbc2f9c89a9c)


### For dfs02-lily

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5e3221ef-663d-4f2d-9258-62213d8b9731)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/990fca98-962c-4af9-a487-925806414807)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f62f4e9e-2c75-4148-8118-273c4577b180)

### Result 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/bffc5c3c-2063-4819-ae95-f65cc4c8685c)


On WKS01 under your AD named-adm account, you should be able to access the two new shares. Create a file in each similar to that shown below.
* Log into lily.pouliot-adm account 


## `Deliverable 1. Screenshot showing WKS01 accessing two new shares and files as above alternatively you can show GUI screenshots.` 
* I had to redo it so that's why it's showing the directory and what's already inside of it

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5cb4cab3-64d8-4cee-945b-ca7bc6b5f53d)


## `Install DFS`

Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01. 

Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01. 

Add DFS Replication server role to both DFS1 and DFS2. Open the DFS Management Console under file & storage services on MGMT01.


