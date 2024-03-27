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

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/822057dc-8185-4299-8ab6-a5705702e380)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/7ebaa5cf-77f4-408a-a42e-ee3337a99fa9)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ce0e9986-e82a-415f-92a4-f542eb3288a3)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/3ff423f2-ccb2-47aa-a2df-cc21cbef3689)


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





