# SYS265-Lab05 / Automation with Ansible

## [Google Lab](https://docs.google.com/document/d/1NXTbE9QhSiFDoMU14l2OXJkiHiPTpbjFcrOrdrkVVLU/edit)

## [Anisble Resource](https://docs.ansible.com/) 

***

# `Lab | Automation with Ansible`

## `Don't forget to add the VM to LAN and set a Snapshot!`

### Systems Administration 1 featured a very short introduction to Automation of Linux Administration using Ansible.  We will extend this in Systems Administration 2, to include more advanced topics as well as the inclusion of Windows.  We will control our heterogeneous server environment using Ansible on Ubuntu.

***

## Your vSphere Environment

### Please Power down and say goodbye to web, nmon, and docker.  These systems will be deleted by tomorrow to make room for several new VMs. You keep ad01, fw01, mgmt01 and wks01. 

***

## `NEW VMs`
### controller (ubuntu), ansible1(centos) and ansible2(rocky)

### Networking
* controller 10.0.5.90

* ansible01 10.0.5.91

* ansible02 10.0.5.92 


### Linux Accounts
Create the following Linux accounts:

* On controller, create a named sudo user (your name), & another sudo user named ‘deployer’

* On ansible1 and ansible2, create a sudo user named ‘deployer’

* All deployer passwords should be the same

### Regular Setup
Not domain joined

***

## `controller setup - Ubuntu`

### Needed Items:

* Ip Addr- 10.0.5.90/24
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* Domain: lily.local
* Create a named sudo user lily, & another sudo user named ‘deployer’
* Add it to the DNS server 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/543ee002-ee9d-44d4-b22f-5e93fe760b09)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/64db96aa-ef62-49e0-a0a3-4ed20ceeaf33)

### Since this is Ubuntu, instructions from a past [lab](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9004) can help with instructions. 

```
cd /etc/netplan

vi 00-installer-config.yaml 
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/563b495a-bf10-4465-a146-aea2b5cafd31)

### To check and make sure there are no errors 

```
sudo netplan apply
```

### To change hostname to controller-lily

```
sudo vi /etc/hostname
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ee57f292-d898-4f2d-8a5c-aada733438ff)

### Adding a sudo user lily 

```
sudo adduser lily 

sudo usermod -aG adm lily

id lily
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/281766c2-6389-4dfb-ab59-e134f5421bdf)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/27386f77-3dc3-43f4-9d19-948562c402fd)


### Adding a sudo user deployer

```
sudo adduser deployer

sudo usermod -aG adm deployer

id deployer
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0f7df5c3-08ec-4246-8727-46e28244ac6d)


### Adding sudo to both lily and deployer

```
sudo usermod -aG sudo lily/deployer
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/cc973871-747d-4b76-9374-acc82e3ee5f2)


### Update cloud.cfg to save the new hostname

```
su - lily/deployer

sudo vi /etc/cloud/cloud.cfg
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4007ba2f-4c78-4454-8982-bfb16edb1081)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a346df67-2d98-423a-b6f1-36615b22fdbe)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6c2b7008-7f4d-4b63-9179-a3c946750958)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6cc22789-c3b7-485b-baa2-d7737c70bf5d)

```
sudo reboot
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/cbd8bfa6-397e-404e-b1eb-abd81c8054af)


### Disable the SSH root login. PermitRootLogin yes replace the word Yes with the word No. Save and then reset the service

```
vi /etc/ssh/sshd_config

sudo service ssh restart

sudo service ssh start
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4f74acfc-8c56-47d2-97ea-a3f85390bed4)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/42b608a8-f4d4-4361-82d0-c07c0bd7dc2c)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6e839be8-a07a-4aee-b696-43c362d62c02)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4f8f9240-93fb-4c83-9bcc-42d7cc911dd7)


### Adding controller-lily VM to the DNS

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a98c686e-88d1-42ac-950b-f32bfba8d2c3)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/61cd83ac-3194-4e78-afdc-0d6957530465)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f3a28d04-47e5-4df2-acb7-f7d78e06645d)


***

## `ansible01 setup - centos7`

* Ip Addr- 10.0.5.91/24 
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* Domain: lily.local
* Create a sudo user named ‘deployer’
* Add it to the DNS server 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/468e56b6-d7d0-49ce-99d4-e86f7c8f2420)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4c99f34e-ac58-4634-881c-720b71d3c3b6)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4457f649-f3fd-4d8f-987f-d5c19c10cc60)

### Setting connections and hostname 

```
nmtui
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/3feba071-6d94-41cc-acd6-2b53c710ccc6)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/419f4cb2-7954-4f66-9a04-5932a32cc589)

### Restart the network 

```
systemctl restart network
```

### Adding the deployer sudo user

```
useradd deployer

passwd deployer

usermod -aG wheel deployer
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/fe0a3063-5f24-45ea-9518-da8ddb327788)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/96f286b9-b7c7-4f2c-ad2e-4c4a0b205ed8)

### Disabling root SSH

```
sudo -i

vi /etc/ssh/sshd_config

systemctl restart sshd

systemctl start sshd
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/2215d3af-bda2-49bc-82d8-264e0e08f363)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b83a48f1-3a70-45cc-a64b-8c7737fca7a4)

### Add to the DNS Server in Mgmt01 VM


![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ddc95068-5500-4375-8117-276287efc2af)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0a5d9364-99a1-49b3-b491-d75fcc6e56eb)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e954dd93-be79-43f8-b484-6aa042f33840)

***

## `ansible02 setup - rocky`

* Ip Addr- 10.0.5.92/24 
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.5
* Domain: lily.local
* Create a sudo user named ‘deployer’
* Add it to the DNS server 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5cd670e1-ae79-4938-94d9-fd2ed20d0f13)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6c2eba76-83f4-41ca-a402-548db4e0d194)

### Setting connections and hostname 

```
nmtui
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f3703686-b8be-487f-8596-7fea4580cb8d)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a7256673-cad8-4b9d-9a91-584ce21bdc61)

### Restart the network 

```
systemctl restart NetworkManager

systemctl status NetworkManager
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/453ec960-ad59-4c09-a3c2-eb4acd7d5803)

### Adding the deployer sudo user

```
useradd deployer

passwd deployer

usermod -aG wheel deployer
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a3674cd2-c58c-4fed-8fa2-052a1e8a6188)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a1245084-c70f-4303-a598-cf646ed7b1c3)


### Disabling root SSH

```
sudo -i

vi /etc/ssh/sshd_config

systemctl restart sshd

systemctl start sshd
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/64aebaff-40a8-40c4-ba0c-d18106e811bf)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e6653ac5-9b50-44a9-b0c3-29be2ef7f97c)

### Add to the DNS Server in Mgmt01 VM

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/62314e60-62b1-46b0-abb1-584e026907cb)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e8488909-68c8-40a0-9bee-1864c50150c0)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/aa379a60-0249-45a7-b9f4-afb112a2b8c1)

***

## `Deliverable 1.  A screenshot similar to the one below showing an SSH session from mgmt01 to controller and within that session a DNS lookup for controller against ad01, pinging ansible1, ansible2 and champlain.edu`

### Reminder: controller doesn't have a 01 or 02 in the name.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e5fa361c-7dc0-4fc1-b595-00f7b5bf51da)

***

## `Deliverable 2.  Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b3406761-fccb-4a12-bf1d-40cab349948c)

***

## `Installing Ansible`

### Use the command below to install ansible (staying in the root@controller-lily)

```
sudo apt install ansible sshpass python3-paramiko
```

***

## `Deliverable 3.  Provide a screenshot similar to the one below, indicating a successful ansible installation:`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4cf5bfe9-9b86-409c-92ea-2943c1fa1aa4)

***

## `Create /etc/sudoers.d/sys265 on all Linux systems.`

###  Although it is not uncommon to update /etc/sudoers directly, it is far easier to script the addition of a file to /etc/sudoers.d.  The following line allows the deployer sudo user to elevate without a password.

```
cd /etc/sudoers.d

nano sys265
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b1ecf187-1f96-4d12-b4fc-ad4f5ed3ff90)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/3e57fbb1-a776-407a-9cb1-4710f6e19d32)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/05e6bf64-7ed3-49d7-908c-86019f2ccbe5)

### As the deployer user on controller, create an RSA keypair `with` a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible1 and ansible2. [Done this in a previous lab](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/wiki/Lab%E2%80%9005#rsa-keypair)  Another resource can be found [here](https://www.psychz.net/client/kb/en/how-to-generate-ssh-keys-on-linux.html#)
* The -i is for identity, it didn't show up in the instructions referenced but I was being paranoid and added it 

```
ssh-keygen -t rsa -C "sys265"

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible01-lily

ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@ansible02-lily

```
### The id_rsa file is the private key and the id_rsa.pub is the public key

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/186a3c05-72af-4f01-ab2c-54d0364ebc51)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6258b8ab-df3b-473f-b1ce-d37229353cc6)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5edc032f-3147-4ef2-b51f-4ecfd0d256be)

### ssh-agent allows you to decrypt your private key, in this case for 4 hours so that you only have to type your passphrase once every four hours. The eval command will test to see if ssh-agent is running, and if not, it will run it.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f0beb226-43d1-4362-9499-aeafc8768729)

***

## `Deliverable 4.  Demonstrate passwordless ssh with rsa authentication to both ansible1 and ansible2 from the controller.  Provide a screenshot similar to the one below that shows passwordless authentication and then passwordless elevation to root on each system.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/bca097e1-30af-4594-a342-615ef241d820)

***

## `First run`


### Setup the following directory hierarchy and inventory file on controller-lily.  The assumption is that ansible01-lily and ansible02-lily resolve via DNS.  Run the first ansible ping.  

### Head into controller-lily in the deployer account 

```
pwd 

mkdir -p ansible/roles

cd ansible/

echo ansible01/02-lily >> inventory.txt

cat inventory.txt 

ansible all -m ping -i inventory.txt
```
 
![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/38db4c2e-ff06-41ac-8c43-e60c427a7f66)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/d295311e-cd5f-4cc5-9f73-621712df4baa)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4dc7e9d8-5fa8-4342-a213-117f5a5e6d4e)

### Try a few ad-hoc operating system commands similar to the use of id below.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/639a79f0-705f-45b3-9b84-a3326e76aef8)

***

## `Deliverable 5.  Provide a screenshot of one of your executed commands (not id)`

### I will be testing out the -a "free -m" command, which shows how much memory each VM has, along with how much is used up and available. Resource for the command can be found [here](https://medium.com/@saurabhdahibhate50/mastering-ad-hoc-commands-in-ansible-a-comprehensive-guide-506e81dcd9b2)  

```
ansible all -a "free -m" -i inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/581d3408-a234-49ea-b975-ef790d3dee13)


***

## `Update your inventory`

### Update your inventory to categorize your ansible2 host by type.  Then test ping against just the hosts under the [webmin] tag

```
ansible webmin -m ping -i inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a9ba99b8-7dc6-4eb7-acc0-48ebd59824c7)

***

## `webmin playbook installation`

### [Ansible galaxy](https://galaxy.ansible.com/) is similar to Docker Hub and contains a rich set of Ansible scripts.  We are going to use a relatively simple script that installs an administration tool on our Centos server.

## `Troubleshooting`

### The command to install semuadmin.webmin was not working and I decided to check the ansible galaxy itself to find it but the github for that webmin role doesn't exist anymore. 

### I decided to see if any other installation had the webmin role and I found oufy.webmin. The link to the website can be found [here](https://galaxy.ansible.com/ui/standalone/roles/oufy/webmin/install/) and the GitHub can be found [here](https://github.com/oufy-ansible-roles/webmin)

### The download worked when I tried applying it to the command below 

```
ansible-galaxy install oufy.webmin -p roles/
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4d866dda-5921-4974-8fdd-9f0a7100674e)

### Configure the inventory so that ansible2 is in the webmin group.  Create a playbook called webmin.yml within the roles directory that has the displayed content. Recall that there are 2 OS families in play for ansible here: Redhat and Rocky (syntax hint). Don't use tabs, use two spaces for indentation. 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5929b1ff-a8d6-4bd2-9477-9661d842d911)

***

## `Execute the playbook (may take a moment):`

```
cd ..

ansible-playbook -i inventory.txt roles/webmin.yml
```

*** 

## `Troubleshooting`

### Kept getting an error when trying to use ansible-playbook 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e2da8c52-15b4-41b3-ba46-aaa8f5878625)

### Going to try and install Webmin and see if that helps. The instructions are found [here](https://www.digitalocean.com/community/tutorials/how-to-install-webmin-on-debian-10)

***

## `Troubleshooting`

### Since both ideas above are not working, I will try  to use this loop-around with the instructions [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-webmin-on-centos-7)

### I will be using ansible02-lily as the deliverable asked for it to only affect that VM

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/1c8cd93f-bf55-423b-9b2f-b405d281bf1f)

### Yippie This method works! 
* Used the root and chaplain pass given with beginning VMs

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/7117d323-e9c0-4df4-a51b-ee8cce1a1fa3)

***

## `Deliverable 6.  Provide a screenshot that shows some aspect of Webmin's logged-in interface like the one shown below:`


![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/96dd6d07-c010-428b-b13a-41ee1a3059f6)

***

## `Ansible Galaxy`

### Head over to galaxy.ansible.com and spend some time looking for roles that are built for CentOS, Redhat or EL version 7.

_I decided not to use this but it would be a cool project for later their website has a heck ton of cool stuff. [PHP Ansible Galaxy](https://galaxy.ansible.com/ui/standalone/roles/geerlingguy/php/) and [geerlingguy website](https://ansible.jeffgeerling.com/#)_

### First get rid of ansible02-lily since the next deliverable will be for ansible01-lily

```
cd ansible 

nano inventory.txt
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c59e9f8d-7962-4045-96f5-9a9dbb0d34b8)

### Added a new port 80 to the ansible01 firewall

```
sudo firewall-cmd --permanent --add-port=80/tcp

sudo firewall-cmd --reload

sudo firewall-cmd --query-port=80/tcp
```

### Downloading this role that creates a simple Apache server. The website on Ansible Galaxy can be found [here](https://galaxy.ansible.com/ui/standalone/roles/allanroque/deploy_apache_server/documentation/)
* This role provides a straightforward Apache web server installation, perfect for testing and demonstration purposes. It's designed for simplicity, enabling quick deployment of an Apache environment suited for development, demos, or educational use.

```
cd ansible/roles

ansible-galaxy role install allanroque.deploy_apache_server
```

### Creating a new yml file called apache.yml in the roles directory 

```
cd roles

vi apache.yml
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/111d21ad-b780-4299-8e9f-d5dada81872a)

```
cd ..

ansible-playbook -i inventory.txt roles/apache.yml
```

***

## `Deliverable 7:  Deploy a different role to ansible1.  Provide a screenshot of your successful playbook execution`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/9e4fae3a-263c-48d1-854a-17947b16ff1d)


***

## `Deliverable 8:  Provide a screenshot of your new service functionality from a remote client perspective.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/340f8809-5edb-45fd-ac0a-95a34ac62777)

***

## `Windows Automation`

In Systems Administration 1, we explored the basics of Linux automation with Ansible. We will now see how Windows Administration can be achieved using the same framework.

***

## `Preparing MGMT01 for Ansible`

### Beginning in Spring of 2021, we will start using SSH services on Windows Systems in lieu of WinRM, so these instructions may be different from ones you have seen before.  SSH has been pre-installed on MGMT01 and on WKS01 but is not typically default.

### Make sure OpenSSH is running on mgmt01

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/d9d43030-a345-4e61-ac5c-e4965a783fcb)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e9e25dd7-accc-42d5-bfd9-a6866a71586c)

### I don't see it there so I must install it first. One would install it in the following manner from an administrative powershell prompt:

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd

Set-Service -Name sshd -StartupType 'Automatic'
```

***

## `Troubleshooting` 

### Keep getting this error that the add-windowscapability service cannot be started because it is disabled or because it has no enabled devices associated with it.

### I checked all of these sources below but they still would not get rid of the error
* [Install OpenSSH]()
* [How to Install SSH Server on Windows 2019]()

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6df3b95d-2587-40cb-9adf-dd6814dc0bf1)

***

### `Despite not getting that to work, the lab still manged to work on it's own`

## `Set Powershell to be the Default Shell for SSH`

### If you get a normal command prompt when logging in over SSH, Run the following 2 commands to change the ssh shell to powershell (*Could Copy/Paste this, instead of typing)

```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a166bccb-bf2f-4019-b174-b06b86210fa2)
 
***

## `SSH into mgmt01`

```
ssh lily.pouliot-adm@lily.local@mgmt01-lily
```

***

## `Troubleshooting`

### The ssh kept freezing and wouldn't give me any output after giving it a few minutes to think. 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e38fe74a-20bd-4658-bc27-d3c62c8f758a)

( ・⌓・ )


### Savannah Ciak gave me this link to try out. It can be found [here](https://www.saotn.org/install-openssh-in-windows-server/)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/3b74df0d-7153-43dc-9caa-43f61e3eb133)







