# SYS265-Lab00 / Routing and Windows

## [Google Lab00]()

***

# `Notes and Instructions`

## `Lab`

Please make sure you do this lab successfully + completely, as it will serve the base environment for subsequent labs. 

Reminder: Every VM has capacity for only one (1) snapshot, which you create so utilize them wisely (convenience vs. risk):

VMs are powered down
* In order of precedence: clients > member servers (joined to AD and are not a DC) and non-member servers (not joined to AD) > DC > FW

Create Snapshot w/ description as notes

VMs are powered up
* In order of precedence: FW > DC > member and non-member servers > clients

If you do not take a snapshot, then you have to troubleshoot in order to win. There will be no VM swapping/switching.

_Every VM SHOULD HAVE A SNAPSHOT. It is labeled as BEFORE CHAOS_

***

This lab will rely on some of the skills you have already learned in Systems Administration 1 and Network Protocols.  
* You will build a simple network that will serve as the foundation for future labs. 
* It is important that you make this a reliable build that you have total familiarity with because subsequent activities will use this architecture as a point of departure.

Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

The figure below shows your lab architecture after Parts 1 and Parts 2 of the lab are complete.  
* In part 1, you will establish routing and concentrate on the Windows portions of the Architecture.

(This is an example of the lab architecture after this lab is complete)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/48c3d3d9-a799-4ff3-8a9e-30c9849a73a7)

***

## `Requirements`

### `FW01`

Firewall is a pfSense router + firewall + gateway that you will need to configure in order to route traffic between your private network and your public network. 
* As in SYS-255, FW has two network interfaces.

You will have your unique public IP address assigned via on the Canvas home page

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b10e6ac7-b984-4771-bd0f-b73c902375d9)

WAN IP - 10.0.17.114

### `Virtual Networking`

The following screenshot shows the appropriate virtual network configuration for fw01.
* Had to add new device 
* Pick new network adapter 
* And select the one that says Lily 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/dff6bde7-c60b-45d4-993d-8f909286d660)

### `OS Configuration`

Configure pfSense similarly as you did during SYS255.  If you run into trouble, here's the link to the [SYS255 Lab that covers pfSense](https://drive.google.com/open?id=1a-Kwc611NmL5LO5RuOpHpx0TWYslicZX). 

[Notes from my old Github](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_01)

A couple of pointers:
* It will take a minute or so for a timeout to occur when configuring interfaces.  It is waiting for a dhcp server that just does not exist.
* We are not using VLANs
* VMX0/em0 and VMX1/em1 are WAN and LAN respectively
* Your `WAN interface will be set to your assigned IP`, while the `LAN IP will be set to 10.0.5.2/24`
* Your `WAN upstream gateway address is 10.0.17.2`
* We are `not` using IPv6 on WAN nor LAN
* We are `not` using the firewall for DHCP on the LAN

To find the MAC Addresses of the WAN and LAN

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/19e4a804-935a-443a-90f1-f14285317926)


To check and make sure that the MAC Addresses Match. For due diligence, double-check the MAC addresses to match what vSphere displays above.







