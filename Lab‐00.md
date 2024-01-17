# SYS265-Lab00 / Routing and Windows

## [Google Lab00]()

***

# `Notes and Instructions`

## Lab:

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

This lab will rely on some of the skills you have already learned in Systems Administration 1 and Network Protocols.  You will build a simple network that will serve as the foundation for future labs.  It is important that you make this a reliable build that you have total familiarity with because subsequent activities will use this architecture as a point of departure.

Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.










