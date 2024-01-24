# SYS265-Lab01 / Routing and Windows

## [Google Lab](https://docs.google.com/document/d/1SaO3K7U9qxij4pR7phmlbCxiTi09qq7AyW_Bh4nqjA4/edit#heading=h.g9pgy7myfjsm)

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

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ce165509-11ee-4e73-806b-1b6111717e00)

Now assigning em0 to WAN and em1 to LAN
* Make sure to say no to VLAN since we are not using it

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0c673526-7694-47bb-942c-36faf3fff259)

### `Set interface IP address`

The first interface em0 will be assigned to a WAN address that is set to your assigned IP - 10.0.17.114
* Choose option 2 - Set interface(s) IP address
* Say no to configuring IPv4 address WAN interface via DHCP 
* Using a 24-bit subnet mask For the WAN
* WAN Upstream gateway is 10.0.17.2
* Use the gateway as your IPv4 name server 
* Not be using IPv6, respond no when asked about DHCP. 
* Press enter to bypass IPv6 configuration

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2ebb91c1-ea93-476e-bfc0-94ef10124e83)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7ab276e0-ce9a-43f1-9b74-d7893d29f4f8)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e0dc3d69-9ed4-42b5-af02-2ae28fb883eb)


The first interface em1 will be assigned to a LAN address that is set to your assigned IP - 10.0.5.2 /24
* Choose option 2 - Set interface(s) IP address
* Say no to configuring IPv4 address LAN interface via DHCP 
* Using a 24-bit subnet mask For the LAN
* Not be using IPv6, respond no when asked about DHCP. 
* Press enter to bypass IPv6 configuration
* Do not revert to HTTP

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2bab6981-97f4-453c-8832-1b47e705e618)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2166e862-d92c-44ff-b1d5-0eab38f2be14)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/9f057471-d50f-458b-ada4-eef23426f8e4)


When done, your console should look similar to this:

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b5f3182f-b167-45f7-96d5-2011cc48d011)

`We will complete our configuration using the web interface from our Windows 10 system (wks01)`

You should also be able to enter a shell (8) and ping google.com

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a157cd72-5d46-413a-a0a9-c7e139040f02)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/cfa346f8-ac39-4135-870e-35273a301e4b)

***

## `WKS-01`

### `Virtual Networking`

Make sure WKS01 is connected to Lily LAN network | And press OK to make sure it saves

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3bca77c6-8ed1-4aa7-af73-dc8cd908e86e)

### `OS Configuration:`

The Windows 10 desktop system (wks01) will display the champuser username, which is our deployer account. 
* You will need to set up a new Local Named Administrator account, which you will use for the rest of the term.
* Here are [specific instructions](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?usp=sharing) on how to add a new Local Named Administrator account.

Go through the normal configuration steps:
* During 1st boot, the setup asks to “Connect Now to Save Time Later” > Select No
* Username: yourname (you may need to add a new local administrative user)
* Adjust your privacy settings by turning everything off when prompted
* Give wks01 a static `IP address of 10.0.5.100`, `netmask of 255.255.255.0` and a `gateway and DNS of 10.0.5.2` (your fw01 LAN interface).  
* Give your system a hostname of `wks01-yourname`.

Notes from past Github that cane help - [Windows 10 - wks01 section](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_01)

Original User: champuser

Orginal Pass: Ch@mpl@1n!22

Right-click on “This PC” when typing it into the search bar, Click “Properties” Click on “Change Settings” Click “Change” next to “To rename this computer…”
* Hostname -  wks01-lily
* Hit apply and OK

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/650f4301-081e-431d-a47d-c511012a2acf)

### `Set up a new local administrator account, which you will use for the rest of the term.`
* Add a new local user and don’t forget those password reminders
* `NEW USER - Lily-Admin`
* `NEW PASS - Lily`
* Password Never Expires
* Hit create

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/371a808f-8b1c-4a59-b78e-8936bd9bddac)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/99ccf7bb-6ced-4885-a417-def8c3fad5e9)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/211f99fc-6731-4fdc-bdb3-792c170c5ee2)

### `Add this new user to the local administrator's group`
* Click on properties on the new user
* Go to Member Of
* Pick Add
* IT IS \ NOT / FOR SOME REASON
* Hit check name and it should underline
* Hit OK and then Apply and then OK again

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/83c90f9f-676a-4b8a-85a3-83134e722297)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a5def4dc-3057-4cdf-a766-600d291ccf24)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4894d2dd-4617-455c-aaba-4a1223d022de)

### `Logout and Login again`
* User - Lily-Admin
* Pass - Lily

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e16484fb-3982-4fdd-a29e-af4245bdb56d)

### `Give wks01 a static `IP address of 10.0.5.100`, `netmask of 255.255.255.0` and a `gateway and DNS of 10.0.5.2` (your fw01 LAN interface).`
* Go to the control panel 
* Network and Internet
* Network and Sharing Center
* Change Adapter Settings
* Ethernet0
* Properties
* pick Internet Protocol Version 4 (TCP/IP) Properties
* Fill everything and hit OK

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d548772e-a75a-425a-ad4b-12ca28404f84)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c533981c-5a60-4751-9046-e12efffd9b41)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b198f897-cbbe-4c6a-a937-8e7119c8bd6e)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/58a44840-282f-4d19-839f-c4befb1c2aae)

Pro Tip:
* Get the Ethernet0 in network connections and then place it out on display for a shortcut

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c8d97dee-2016-4b3c-8db5-cc94c8ed4352)


### `pfsense`

Navigate to https://10.0.5.2 and login using admin/pfsense
* Proceed anyway even if it says there are security problems

Default Stuff

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/06ec4719-33c3-47d7-8cca-d31a8b65a261)

Follow the FW wizard and make the following changes:
* hostname  -  `fw01-lily`
* Domain  -   `lily.local`
* Primary DNS Server  -  `8.8.8.8`
* Uncheck block RFC1918 Private Networks (Step 4)
* If you change the password, take steps to remember it
* ADMIN PASS - `Lily`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5c760e3a-7872-43f2-83c4-16d9d6d31278)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/532e49b1-91a4-4b4a-8b81-562d629c6c37)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a46eee04-8c36-4e20-b772-4f9096fabc77)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/64f67ecb-7144-41af-9257-be97d40a7401)


Your Windows 10 system, WKS01, should be able to ping your LAN's default gateway 10.0.5.2 and resolve and ping google.com

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8ab2836a-d89a-4ea7-8663-a866fdf983f0)

***

## `AD01 - Server Core`

### `Make sure AD01 is on your SYS265-LAN network`

[Old Github notes to help out with this section](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_07)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/13dc962f-c10d-4b60-94de-93140855dfd9)

`Change and record the new administrator password for the Server Core machine. Using sconfig, configure the following:`
* NEW PASS - `Gu!nea(ove22`

Network Settings
* IP:  `10.0.5.5`
* Netmask: `255.255.255.0`
* Gateway: `10.0.5.2`
* Preferred DNS: `10.0.5.2`
* Computer Name: `ad01-lily`
* Manual Windows Update

_**This is important, renaming your server after AD installation is a recipe for disaster!**_

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7ce81857-c9f6-4db4-8032-4e4ac9ec5207)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7a8ed2f2-ff5b-4855-bade-ec7dcbe549cb)

`Then do sconfig again`
* Follow the photos 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ebc2e4f7-03dd-4b87-8ef1-1b320934916a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ce40ec1b-dc24-4eb8-bcb1-a127c23fed42)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c281c25d-4d8d-41b3-943e-e690c8546102)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/991e8530-6b00-4459-a7e3-6c252fc51ac4)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/88709938-b9ab-4e84-b0a9-82936f96392a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a13aed52-f7cd-48a5-bfd2-2a2dafaaf21d)

Press enter for no alternate DNS server since there will be none

Press 13 to restart the server

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5edf3036-2ed8-4489-88a7-a9f77e3ca33a)

`Then do sconfig again`

When rebooted, the sconfig screen should look similar to:

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e1412598-44da-4d4c-a303-d8f8b228440d)


### `Installing AD on Server Core.`

In previous courses, you have relied on the GUI to install AD.  This time, we will use PowerShell.

On AD01, invoke Powershell and use the CLI to install Active Directory and create a new Forest with a Domain Name of yourfirstname.local (not hermione.local…)
* Just exit the command line and type powershell

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a7814f8e-2932-4136-8156-a7089a8bb107)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/991ed420-b7fe-427c-9fff-1b63b6a50dd6)

Install the Forest with the following command:
* PASS - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/76a0a39e-a6fe-4db5-a6cb-ad7428f178a5)

Read through the install prompts, and it will take some moments & of course an auto reboot.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8fa8417d-dd9f-4c47-96c6-8096ad6c106f)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5583d9ea-5b37-4b1a-bbbc-54af241d2e7f)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/64e053b7-794d-4f87-839d-f3816a9cf1b0)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/722d8ab1-03b7-410c-8b34-6ecdfc19c842)

When complete, you should be able to show that you are the Domain Admin account of yourname.local, and NOT the Local Admin Pre-AD account
* (this Local Admin account is suppressed on Domain Controllers, but not on Member Servers or Clients):

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8794539f-0192-471a-a0dc-ec659954b554)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f5687f37-b6cf-4d37-a700-9b4b2162ce3a)

***

## `Configure MGMT01`

MGMT01 is a Server 2019 with GUI. Its job will be to remotely manage any server core systems. 

It should be configured with Network Adapter 1 on SYS265-LAN-your.name just like the other LAN-based VMs.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/51ff461f-3949-451c-9f2c-3216878787e7)

If you are asked for an activation key, skip that option.
* PASSWORD - `Gu!nea(ove22`

Things to do:
* Using sconfig from command prompt, make updates manual
* MGMT01 should have the `IP address of 10.0.5.10`
* `gateway of 10.0.5.2`
* DNS should be set to the `IP of ad01(10.0.5.5)`
* Hostname should be `mgmt01-lily`
* Join it to `lily.local`

Enter sconfig from the search bar

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/28c2f144-2854-4edc-b38a-abf25d569840)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e6ac4ef7-00a1-4665-8f51-81f22e1eead0)

Go to control pannel on the search bar

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0f2c2f3d-460b-435b-b7b9-03a3af919565)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/75e25ebc-9f7b-4a29-9c27-3c3672fc9122)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3b542ccf-61e6-44b4-b034-010978ad3d63)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/cde7dd4f-8e7a-451e-992f-15e12c0d23f9)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5ee1ab79-865e-4c96-8056-69f86b360c86)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7f3b4c05-f636-4f0c-89a3-090bf1ac4986)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/322f3a49-132d-43b6-9c5f-7751290539b0)

Then add the following to the rows:
* MGMT01 should have the `IP address of 10.0.5.10`
* `gateway of 10.0.5.2`
* DNS should be set to the `IP of ad01(10.0.5.5)`
* Hit OK and OK again 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/20bcb50e-c925-4cbd-be78-a4a1ea857f5c)

Enter sconfig from the search bar
* Hostname should be `mgmt01-lily`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ab45897d-c33f-4fc4-a8d9-0b0ff321c62a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/eef4c3ae-1462-49c1-b0ab-c2e3c14243ee)

After changing the server name, reboot the server and then join your Active Directory Domain using sconfig's Domain/Workgroup option (it might sit there for a couple minutes) * `lily.local`

Steps taken to fix this since it was not working (not letting me into the domain)
* THIS IS THE USER THAT I AM TRYING TO GET INTO
* PASSWORD - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/305ef108-daa8-4078-b328-991ff6f2d325)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/02e1f6f8-152f-4994-984a-ae5d9a1d4048)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5f2dfccd-34a3-456d-91db-105d70b90f87)

### `Reboot, log in to the domain (not the local host) as lily\administrator`

**logged out and got into my other account through mgmt01-lily:**
* USER - `lily\administrator`
* PASS - `Gu!nea(ove22`

### `On MGMT01, figure out how to Install the following Features on mgmt01:`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8292db87-6b81-4e85-8a19-f6dbbfc736b8)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5519a09c-878f-4f46-ac1a-98a03e7f2336)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b579e415-76f4-435f-9273-5b157f4151e3)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d08239f0-0f45-4d95-8355-c9f80989f6c6)

Skip Server Roles, we want to go to features! 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0d1cb8a6-d165-4b52-a247-02533f227032)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/04dcbf0c-c330-42b9-bfe7-c1a2c84a1ce6)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/51c7f049-4980-459b-b9fd-5e61d60894da)

### `Using Server Manager on mgmt01, add ad01 to the list of managed servers.`

I noticed there was a problem when it came to ad01-lily connecting to my mgmt01-lily VM, so I checked back and noticed I did not set the default gateway correctly 
* I then restarted the VM too after this 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c77f76f0-24a0-476a-b4a6-51acf0e22e6a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b56834e8-5ff4-4f7b-8fd2-e395518a9527)

I also double-checked to make sure that the DNS for mgmt01-lily was set to the IP address of ad01-lily 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7213df0e-32e6-4029-a89a-ebd548a53368)

Double click once it finds the right VM 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3e3245c0-fe53-4d7e-918c-77be90d5e0be)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e93bc885-6172-400f-9b5c-5533e032aab4)

I restarted the VM just in case

*** 

## `Still in mgmt01-lily VM`
### `Domain Users`

Using Active Directory Users and Computers, create the following named users
* lily.pouliot (normal user)
* lily.pouliot-adm (named domain admin)

Add your -adm account to the Domain Admins group

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a99cbfdb-86ee-40ed-94e9-dd6569f87b11)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a98b0585-f0ba-459f-8ea8-64f89dfa93aa)

Creating the lily.pouliot normal user 
* Full Login - `lily.pouliot@lily.local`
* PASS - `Gu!nea(ove22`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7a465f9c-e95f-48b0-87a5-dc7bd9c62e76)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/164b8199-3f3f-42cb-8328-ca9b0d69ff41)

Creating the lily.pouliot-adm domain adamin user 
* then adding the -adm account to the Domain Admins group
* Full Login - `lily.pouliot-adm@lily.local`
* PASS - `Gu!nea(ove22`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b86317ac-cead-403a-9e39-bbfef70e1eca)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/df5d64a8-2ae4-43a8-95a3-a58310546b0f)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/98d890f9-c0a1-4c0d-bc29-4ea4b07aefbc)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1aa23920-c0bb-4878-a39b-122e1a7d4c54)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/859e48d1-2079-4cea-8a0e-858752e5b6ea)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/6fc94ab7-d954-47d1-b11b-d83ef293ac34)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/bf7eaa69-d0f4-4bf7-92cd-75858006623a)

*** 

## `Still in mgmt01-lily VM`
### `DNS`

Create a Reverse Lookup Zone for the 10.0.5 network

Create an A record and PTR record for wks01-lily
* With 10.0.5.100

Create an A record and PTR record for fw01-lily
* With 10.0.5.2

Manually add the PTR records for ad01 and mgmt01.

`Got help from this lab in my old [GitHub](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_03)`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2f9b88d2-54c7-4190-b1dc-ace5a6be0d31)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f857581e-9e98-4192-9875-3a8f98152cac)

`Create a Reverse Lookup Zone for the 10.0.5 network`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f2be4a95-6db6-46df-8c21-48a25f7b5db8)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1c2cc65a-3ee0-462f-bab4-9a01f2a935cc)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e32cec7f-0dd3-4849-a703-7b8301fe8e71)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/da408748-35cc-4a4e-9fd6-5c615e917936)

`Create a A or AAA record for wks01-lily`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7e2b70c8-b34b-4b87-8d79-384171d4ad41)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d232aa6d-85a5-4bbd-97e2-944eeb47d458)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/87f93022-4123-477b-b4ad-3cbc3a8a2119)

`Create a A or AAA record for fw01-lily`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d5da0672-bfd8-4d6a-85b0-40ba10746180)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/88eb1cd9-96d2-4fd2-a315-f3ac2eb9db9a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1a81bf06-befc-44d8-b023-99818b620e2e)

`Create a PTR record for ad01-lily and mgmt01-lily.`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1ad1dd89-e5a9-4a88-8c8f-091f0d25c0fb)

FOR AD01-LILY 
* Hit OK 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/365f2eae-3e57-494f-adb9-8fdb1fa397c3)

FOR MGMT01-LILY 
* Hit OK 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0aa896c9-0e23-4175-809f-7e2b1b4300a3)

The result! Refresh if needed!

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/05b778f6-9512-42fd-af07-268736a7cb96)


**On MGMT01, logout and then re-login as your lily.pouliot-adm@lily.local account.**
* This is just a test to see if it works
* PASS - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/6d57463d-9073-44fa-8cff-c600e2b87403)

***

## `Joining WKS01 to the domain`

### `First be in the wks01 Vm`

Go ahead and join wks01 to the domain as your Named Domain user. 
* What needs to be changed to facilitate these changes?

[This Github of old notes may help](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_02)

[Savannah Ciak's notes were helpful for this section too and I will credit her help here](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab00-Routing-and-Windows)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/64b1ec9d-efb8-4c7a-aea7-60a9b9358346)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/fbec2f20-e2a7-42d3-80a8-5e8a16c67578)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e78a5ea5-e6d3-442e-a4a7-6ac38ab690a5)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d42ed45d-59ed-4b22-a2b5-4785d9c57bde)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1f02fc8f-bd2f-4444-9eac-a4be55f692dd)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0a04cc54-4023-4782-bc66-d32a18913db4)

### I kept getting an error that it wouldn't let me join
* I then went to Ethernet0 > Properties > IPV4 Version 4 (TCP/IP) Properties
* Changed the DNS server to 10.0.5.5
* PASS - Gu!nea(ove22

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/9a462dd5-9f91-4197-982c-db1edfc1d64e)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d32851f1-61be-43aa-9898-a52db85fa0f0)

***

## Deliverables 

### `Deliverable 1:  Invoke powershell on mgmt01 and query the active directory for your three Windows computers:`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1f084953-bd22-45e8-a6e2-1c3c5205245f)


### `Deliverable 2:  Enumerate your two named Domain Users (adjust filter for your name)`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/cb082c3d-49c5-4342-bf2a-7960b119c266)


### `Deliverable 3:  Print your DNS Server address and DNS A Records.`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5c131327-32e3-4b99-bff0-82bbd925df45)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5cc9bc9d-ff27-442a-b837-8d8a9c7f34e2)


### `Deliverable 4:  Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method.  Provide a screenshot.`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/715c7dc3-46eb-472e-b0ae-1afc5b4cd732)

### `Deliverable 5:  Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and output ptr records.`

[Savannah Ciak's notes were helpful for this question and I will credit her help here](https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab00-Routing-and-Windows)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f7ea2186-7939-4c49-ae7b-ad53dc0a022d)




















