# SYS265-Lab02 / Network Management 

## [Google Lab](https://docs.google.com/document/d/15zg7Xm8IgW0d79T6r9zdjtDARImA5Fv8TqAzVAnanxc/edit#heading=h.133pgmnvpyrw)

***

# `Lab | Network Management`

In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties. 

## `Prerequisites`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/023e4558-801e-4566-8952-2ef2bc602a06)

Set up web01: 10.0.5.200/24; web01-Name; does not join AD; everything else
AD is happy, & DNS Names are resolving
* Name: web01- lily
* Add: 10.0.5.200/24
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* lily.local

[Help from an old lab number 3](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_03)

ADDING TO LAN

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/df10f812-1913-4be0-ba8a-4f6b2d0fca83)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/16bafe2a-232f-4eaf-99f0-2348d106a30a)

**nmtui - to start configuring**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/295fc216-9f24-4ee6-b9a6-8e28648560ef)

**Edit a connection > edit > IPv4 Manual > Show**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1fe2bbc1-96a8-4ea3-9323-c0d06c407d66)

**Set a system's Hostname**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/6a94ef1c-024b-41e3-b4e2-dc9c2b3fe7d3)

**Okay > quit > clear > systemctl restart network**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/00a5048e-7425-42a2-9a1c-46f438e37c3e)

**Changing the password for the account that is currently there**
* User - root
* Pass - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8ba4b812-4736-4d52-a60d-2b10e6c47e79)

**Adding a User**
* User - lily
* Pass - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a7bc3e62-9777-4231-8597-4d65d2869f97)

**Add a named user who is a member of the “wheel” group (Linux’s local admin group on Centos).**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0d78a725-6ed8-4248-8de1-85c8555a678c)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4f0ed309-940e-4cd4-aff8-3e9e73d2a158)

**Disable Root SSH**
* [Lab 8 from old notes helped here](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_08)
* Disable remote root ssh access within the PermitRootLogin no flag in /etc/ssh/sshd_config file.
* Use the command vi /etc/ssh/sshd_config

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4f8716a2-09ec-4204-b0f2-ae35553338b7)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3f6fe2dd-50ca-441e-9091-a9e69a25539c)

**:w to write and :wq to write and quit**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b3e22c9d-8dd8-4d64-b74d-ee8d59856254)

**Added to the DNS Server with both forward and reverse lookup zones**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8d805eeb-cb0e-466e-97ea-020818b94e1f)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a98aa86a-dc92-4965-8491-aef10e8f097f)


## `Configure fw01's SNMP Service`

[About SNMP](https://docs.netgate.com/pfsense/en/latest/services/snmp.html)

Figure out how to `enable` SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 

**NEW PASS**
* User - Admin
* Pass - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4f7821b9-c9a6-43a5-a588-ec9a479dfef3)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/db2caba4-842b-4f83-a4fd-0a3f72d96a9c)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/675b84fb-d83b-4fe3-bc50-e22d85f5ce38)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/dfb93661-89d2-4ae4-befc-4ea8611dd6ce)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c1690473-49a8-4f05-8b57-fac14fb3f59d)

**Figure out how to restart the SNMP service**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/27393ac4-effc-4db4-8912-18d1a25a7974)

***

## `Configure nmon01`

You should have a newly provisioned CentOS7 Linux server called nmon01

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8f893bb4-013f-4700-8174-eb1189a1524a)

10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostnamed, nmon01-yourname, records, sudo named user, disable root SSH, and manage with your sudo account via PuTTY or Powershell/SSH from mgmt01 (FYI: last reminder)
* Addr - 10.0.5.11/24
* nmon01-lily
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* lily.local
* Add a sudo-named user
* Disable root SSH
* Manage with sudo account via PuTTy or Powersheell/SSH from `mgmt01-lily`

[Help from an old lab number 3](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_03)

[Help from an old lab number 4](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_04#sys255-lab04--dhcp)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/94eee06a-d9f3-42a9-8feb-0058067a597e)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c82c69fd-c464-45a2-8969-cf3a732f024d)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/98346922-6d63-4251-95a1-d25df7096064)

**Edit a connection > edit > IPv4 Manual > Show**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/eb78f64a-047e-47d3-b814-6425b4bbfc0b)

**Okay > Back > Set System Hostname**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/120894a1-161a-4c78-824f-0bfc32bd1f07)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7d6b035e-bb88-45ed-8dc0-09445de9f00a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ca0e0f30-26d5-44c3-8772-9fabb3520a6c)

**Adding a User**
* User - lily
* Pass - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a7bc3e62-9777-4231-8597-4d65d2869f97)

**Add a named user who is a member of the “wheel” group (Linux’s local admin group on Centos).**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0d78a725-6ed8-4248-8de1-85c8555a678c)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4f0ed309-940e-4cd4-aff8-3e9e73d2a158)

**Add to the DNS Server**
* Both Foward and Reverse Lookup Zones

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b35cdbc0-4483-49a3-b3e5-209e510ff794)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0f68bc8c-d055-4a95-a179-ea7d450bc726)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1a48a75f-9e11-4d19-a1dc-9cfeab839a19)

**SSH from MGMT01-lily**
* Disable IE Enhanced Security Configuration
* Note: Powershell SSH is somewhat newer, and you may experience occasional keyboard issues. If this is the case, move to PuTTY. To pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e75b9676-f814-428e-b6a3-26d0330d40f1)

**Disable Root SSH**
* ON THE NMON01 VM
* [Lab 8 from old notes helped here](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_08)
* Disable remote root ssh access within the PermitRootLogin no flag in /etc/ssh/sshd_config file.
* Use the command vi /etc/ssh/sshd_config

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4f8716a2-09ec-4204-b0f2-ae35553338b7)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3f6fe2dd-50ca-441e-9091-a9e69a25539c)

**:w to write and :wq to write and quit**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b3e22c9d-8dd8-4d64-b74d-ee8d59856254)


**Downloading PuTTy onto the Mgmt01-lily VM**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3830c855-f6ce-4ab2-9944-3eb22657632f)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3cb539e3-5c01-4ca1-8d2f-e8deee022385)


**Use PuTTy to access nmnon01-lily**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/12615df3-bce4-45e6-8c81-b8577a66d771)


## `Install and test SNMP Client on nmon01`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1de9418d-c19d-45b4-9835-b998db191f6c)


## `Deliverable 1.  Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname).  The output should look similar to this:`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/45f168ab-15ed-4910-991f-04bd5594cb1b)


## `Install SNMPD (a SNMP Server) on web01`

By now you should be remotely managing your Linux systems from MGMT01 via PuTTY or Powershell/SSH and a named sudo account.

**Go to web01-lily VIA Putty**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/acabb838-704c-421f-bb9e-3979e2a23674)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/87cb0db7-36f9-44ab-88e3-a68878f00312)

The default snmp configuration does not suit our purpose. Make a backup copy of /etc/snmp/snmpd.conf and create a new/blank version.
* Edit your new snmpd.conf to reflect the following contents (these should be the only four lines in the file)

**Make a copy of the file first**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a9df7458-68b2-4054-bf17-859d145de8e3)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/842bd258-e141-4358-a0fe-c913afe6457a)

**Enter the file**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b3bdfcc4-2d62-44c3-80a4-385997d4b290)

**It is TOO BIG, so I removed it**

**And then made a new one under the name name**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/172a9578-0939-4cc4-bc62-f12320d1e6a7)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/cdb9e9f1-f1c9-4166-bd03-26f574ccd70b)

**:w to write and :wq to write and quit**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/51a486f3-df5b-439f-be51-bd24d6dafd6d)

**enable and start the snmpd service**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/dc9518c5-e296-409b-bfff-87e1745decc1)

**check the status of the snmpd service and debug any errors**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b59289ef-72d2-4360-99fb-60914e95f60f)

**allow port 161/udp or the snmp service through the firewall permanently**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3adbbe04-26f4-4348-9f11-2487b6b48639)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0e324a01-3e5e-46ad-a39f-68e7c2c5003c)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e0e70955-9eeb-46c1-a6a9-3d9cab8da9ce)

**From nmon01, query web01** 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c865a180-3452-408a-87d7-0bdf505e004e)

## `Deliverable 2.  Provide the output from the following command run on nmon01.`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d4adcb14-6562-419f-b81b-b131ce580ef9)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8f5a96a0-db97-46f1-b90c-8d99a722e9e6)


## `Install SNMP Service on AD01`
### `Figure out how to install the SNMP Service Feature on AD01 using Server Manager on MGMT`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/34377c78-a1ca-483a-8eea-e3dcc08ea7d1)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e532137f-8609-4e85-ad47-debc0aeabe2f)

**Make sure that the server selection is ad01-lily.lily.local and nothing is changing other than one thing in Features. Then Install it!**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/6ffa2740-f70c-4f52-9e2b-f074d07da979)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/fa3f4062-329f-4873-a487-ddbe12d65ce8)

## `Install SNMP Tools on MGMT01`
### `Figure out how to install the SNMP-Tools Remote Administration Feature on MGM01`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b112883b-9191-49ec-a786-cba8933f5e97)

**Make sure that the server selection is mgmt01-lily.lily.local and nothing is changing other than one thing in Features. Then Install it!**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f6597384-4ab7-4ce7-883d-ddf2a56fbf2d)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/05784dbf-3be7-4cc0-924e-7d459e864ff6)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4e72de1a-2961-4e41-8c42-fee1971692fc)


## `Enable Remote Management on AD01`

**Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0bc0f1e9-3025-474d-987e-4a892bb6d973)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/98ddac45-bb0d-4d8c-b1ea-6a45e1e8dfc5)

**We will fix this by invoking a remote PowerShell session with AD01 from mgmt01.  Figure out how to do that.**

**Change the firewall rules by enabling the "Remote Event Log Management" Firewall group.**
* the admin user on ad01-lily is lily\administrator
* I had help finding the command to access ad01-lily from PowerShell from Savannah Ciak, along with this website [here](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/running-remote-commands?view=powershell-7.4)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/72d28947-630e-436a-870e-c8bd86ae0a4c)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/01352154-0f82-4121-952a-37d196de6fae)

**Now try entering Computer Management again**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ca713055-946a-4296-9017-a6067069726c)


## `SNMP Service Security Properties on AD01`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/6353b993-5528-4764-bbe9-930390e3a9a4)

**Hit Apply and OK**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ee63ddea-7b7e-430d-a929-fb393bdc628f)

**Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01.**
 
**Restart the SNMP Service on ad01**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a4e31455-9e28-4b20-9063-839ecf1f793f)

## `Query AD01 from nmon01`

**From nmon01, find out how much snmp information is available.  In this case, 11843 lines were returned from the SNMP query to ad01.**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/bea81a68-7a87-4020-91c9-5095a998caaf)

## `Deliverable 3.  Provide the output of the SNMP system values on ad01 with the following command`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4bc76bca-dd81-4804-aa38-bf95cdfb1d43)


## `Capturing snmp packets nmon01->web01`

**On web01, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII](https://en.wikipedia.org/wiki/ASCII) format.**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d61554a1-7d39-48d8-a7e0-ab6aa90f1dbd)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5570ab20-dc61-42f3-be38-11d2955752e4)

**On nmon-01, run your previous system query against web01.**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7d565a6f-cd59-4264-bc8b-d34491b609b1)

## `Deliverable 4.  Provide a screenshot from the tcpdump session on web01 that shows the clear text community string.  Remember, anyone in a position to grab packets between nmon01 and the target can see this string.`


![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b15f5a51-f539-4eb3-a23f-b4da881d8dcf)

