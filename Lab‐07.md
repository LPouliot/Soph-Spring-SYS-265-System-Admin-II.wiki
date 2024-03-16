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

Remove-ADOrganizationalUnit -Name "Test OU" -Path "DC=lily,DC=local" 
```

### Steps from adding the new OU to removing the accidental deletion from Test OU 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a2faeb64-f6de-462c-a01f-622f3c098f26)

### Step to removing the Test OU

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a452283c-5cd2-4caf-8d2c-3b328a7f52ed)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0f6f28f8-d146-45aa-b5b4-1a2c4eee37a3)

### Finished Product 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/bf672e01-2cb2-4876-aaa9-366c2ead8a20)

***






