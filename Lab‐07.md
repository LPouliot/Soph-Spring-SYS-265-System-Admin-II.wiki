# SYS265-Lab07 / AD Group Policy & SW Deployment

## [Google Lab](https://docs.google.com/document/d/16Nn-ZSmDTRfVU2TdrppVCxhE3XLFbw7To4Y-tU3mcEg/edit#heading=h.x4xmwv619t2u)

***

# `Lab | AD Group Policy & SW Deployment`

## `Don't forget to add the VM to LAN and set a Snapshot!`

***

## `Objectives:`

### Setup GPO

### Deploy Application 

***

## `Prepare an OU, user & workstation`

### Before we get into configuring a Group Policy Object (GPO) within Active Directory (AD), let’s set the AD stage to deploy a software package. Via AD Users & Computers, create a “Test OU”.
* Created by clicking on a new organizational unit 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/1567b7c2-24a2-457c-89f4-4a02eb4aac58)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/30c56ae0-6a78-4103-8a0e-4eadfd77414b)

### Adding WK0S01-lily computer to TEST OU
* Found it in lily.local tab and moved it to Test OU

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/fc2c49a8-b53c-4779-92b5-f9e3f3186c52)

### Moved lily.pouliot from users to Test OU

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/fecc86d0-34ca-4ebb-9d90-04a2b2eff040)

***

###  For some fun … use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.
* Enter PowerShell 
* Run as administrator 


### Depending on how you created "Test OU", you may need to take another step to delete it.
* The commands found for this section can be found in [Miranda's page](https://github.com/mirpag/Tech_Journal/wiki/AD-GPO)
* The command to delete a protected Organizational Unit can be found [here](https://stackoverflow.com/questions/23446858/in-powershell-remove-adorganizationalunit-access-is-denied-how-do-i-get-ac)

```
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=lily,DC=local"

Move-ADobject 'CN=lily.pouliot,OU=Test OU,DC=lily,DC=local' -TargetPath 'OU=Software Deploy,DC=lily,DC=local'

Move-ADobject 'CN=WKS01-LILY,OU=Test OU,DC=lily,DC=local' -TargetPath 'OU=Software Deploy,DC=lily,DC=local'

get-ADOrganizationalUnit -Identity "OU=Test OU,DC=lily,DC=local" | 
    set-ADOrganizationalUnit –ProtectedFromAccidentalDeletion $false

Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=lily,DC=local" -Recursive -Confirm:$false
```

### Steps from adding the new OU to removing the accidental deletion from Test OU 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a2faeb64-f6de-462c-a01f-622f3c098f26)

### Step to removing the Test OU

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a452283c-5cd2-4caf-8d2c-3b328a7f52ed)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0f6f28f8-d146-45aa-b5b4-1a2c4eee37a3)

### Finished Product 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/bf672e01-2cb2-4876-aaa9-366c2ead8a20)

***

## `Deliverable 1.  Screenshot showing only your Powershell commands & output on AD01 via MGMT01:`
* Creating another OU called Software Deploy under your domain.local 
* Moving WKS01 and your regular named account into it, and then
* Deleting the Test OU 
* Extra Cyber Karma if you successfully craft this within an optional .ps1 script.

### (Did all above other than the last extra-credit section)

***

## `Deploying Software via GPO`

### One popular GPO feature is deploying software across an AD domain.

### On MGMT01, download the current Putty x64-bit Windows Installer Package.
* Putty has already been downloaded on this VM

### Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it shortly.

### Need a refresher on how to create & test shares? Here’s a lab from an earlier semester’s [SYS-255](https://docs.google.com/document/d/1IhIrHa8C-i0TBCYNr-SZd7hZsu24WGMEzNHTdxwwRGI/edit).
* Used this to add roles and features that were needed for mgmt01-lily 

### Path:
* Server Manager > File and Storage Services > Shares > Tasks > New Share
* SMB Share - Quick >  mgmt01-lily > share name: software or Users > configure 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b6f8039c-2db4-423d-8a63-0b69260a5472)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f9330994-074e-4001-adb8-90257ecebc09)

### To find the folder, right click on Software and pick open share

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/673e9bc2-6def-45a2-b707-afb9faa04181)

*** 

## `Deliverable 2.  Screenshot showing WKS01 under regular named account, doing a quick test of the new Share on MGMT under your regular named account on WKS01 displaying regular account, hostname & share with Putty’s .msi in it, as below:`

### Through WKS01-lily
* Had to log into mgmt01-lily through my lily.pouliot-adm (named domain admin) account when using the command ```\\mgmt01-lily.lily.local\Software``` in the folder 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a3286821-5951-427f-9112-8982386b68cd)


***

### `Via Group Policy Management feature on MGMT (You may need to install this), create a new GPO named ‘Deploy SW’ within the Software Deploy OU.`

### Adding the feature since it was not downloaded already 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e558d3af-bbe0-4b50-b713-56a7c874c06a)

### Found in tools > Group policy management 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5d2e4af2-91bf-4d6b-a6d7-69e45c2f7c36)

### Forest > lily.local > Click on Software Deploy > Create a GPO on this domain

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5f6c504a-b946-40a0-b013-dee32b3c9b0d)


### Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.
* This can be found by clicking edit on the newly created policy 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/af674502-ceed-485d-9a4b-3c969723e75e)




