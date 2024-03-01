# SYS265-Lab05 / Automation with Ansible

## [Google Lab](https://docs.google.com/document/d/1NXTbE9QhSiFDoMU14l2OXJkiHiPTpbjFcrOrdrkVVLU/edit)

## [Anisble Resource](https://docs.ansible.com/) 

***

# `Lab | Automation with Ansible`

## Don't forget to add the VM to WAN and set a Snapshot!

### Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu.

***

## Your vSphere Environment

### Please Power down and say goodbye to web, nmon, and docker.  These systems will be deleted by tomorrow to make room for several new VMs. You keep ad01, fw01, mgmt01 and wks01. 

***

## `NEW VMs`
### controller (ubuntu), ansible1(centos) and ansible2(rocky)

### Networking
* controller 10.0.5.90

* ansible1 10.0.5.91

* ansible2 10.0.5.92 


### Linux Accounts
Create the following Linux accounts:

* On controller, create a named sudo user (your name), & another sudo user named ‘deployer’

* On ansible1 and ansible2, create a sudo user named ‘deployer’

* All deployer passwords should be the same

### Regular Setup
Not domain joined

***

## `Controller setup`

### Needed Items:

* Ip Addr- 10.0.5.90 
