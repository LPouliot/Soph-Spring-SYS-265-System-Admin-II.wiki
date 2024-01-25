# SYS265-Lab02 / Network Management 

## [Google Lab](https://docs.google.com/document/d/15zg7Xm8IgW0d79T6r9zdjtDARImA5Fv8TqAzVAnanxc/edit#heading=h.133pgmnvpyrw)

***

# `Lab | Network Management`

In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties. 

## `Prerequisites`

Set up web01: 10.0.5.200/24; web01-Name; does not join AD; everything else
AD is happy, & DNS Names are resolving
* Name: web01- lily
* Add: 10.0.5.200/24
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* lily.local

ADDING TO LAN

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/df10f812-1913-4be0-ba8a-4f6b2d0fca83)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/16bafe2a-232f-4eaf-99f0-2348d106a30a)

**nmtui - to start configuring**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/295fc216-9f24-4ee6-b9a6-8e28648560ef)

Edit a connection > edit 



## `Configure fw01's SNMP Service`

Figure out how to `enable` SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 


