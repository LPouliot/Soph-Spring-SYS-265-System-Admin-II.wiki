# SYS265-Lab05 / Git and Linux SSH Script

## [Google Lab](https://docs.google.com/document/d/1_jbO5Ex-njOuN9QCTRvhAYbFcAqMRUFNlW5ZpHd_tx8/edit#heading=h.jg4l86bf3g12)

***

# `Lab | Git and Linux SSH Script`

## Don't forget to add the VM to WAN and set a Snapshot!

### Version control systems are prevalent in today's IT environments.  A firm knowledge of how to store different iterations of critical configurations and source code is therefore important.

### You should already have a git repository, though it may only contain your wiki.  We will add configurations, source files and scripts to your repository to make it far more useful in this class and beyond.

### Sensitive information such as passwords, SSH Private Keys are frequently exposed by inattentive repository owners. Anything other than sample, non-production passwords should not be used or documented.  Private keys should also be left out of even private repositories.

***

# `Part 1.  GIT`

### Install git on docker01

```
apt-get install git
```

### The clone
Replace the example repo and email with your own!

* https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II
* User: LPouliot
* Email: lily.pouliot@mymail.champlain.edu

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/7c9d5bd5-90bb-44c6-b0cc-cac1d9862bc7)

### Create a directory structure
If you haven't done so already, create a directory structure within your local repository that is organized to capture your configuration information.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4e8856f8-27f8-4387-850c-04d471af305c)

### These are test files, there is nothing in them 

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/778bbe05-df9b-43aa-901b-63c148257e0c)


### Add, commit and push.
* Replace the example username and email with your own

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4898533e-3cf9-497d-a048-8906204be7c1)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/64219812-d433-4ca2-b3d4-c1461b64de0c)

***

## TROUBLESHOOTING:

### The Git push is not working anymore because of passwords have been disabled (The instructions are outdated)

### Instead, It's time to set up a personal access key.

The command below shows the current URL, which needs to be changed to have the GitHub username along with a personal access token (with a lot of help from Savannah Ciak and her Github). 

```
git remote -v
```

Steps:
* Find settings in personal GitHub
* Find Developer Settings
* Personal access tokens > Tokens (classic)
* Fill in scopes (did all but be able to delete repositories)
* Save (should be found back in the Tokens (classic) section)

To edit the URL to include username and the token

```
git remote set-url origin https://`USERNAME`:`TOKEN`@github.com/`USERNAME`/`REPOSITORY`
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/2d62ca39-c573-4e41-b018-86934d471e5f)


*** 

### Now that is fixed, add and push the files into the repository

```
git add .

git push .
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c2160959-2065-45f9-9da9-f38b930d81a8)

***

## `Deliverable 1.  A screenshot similar to the following that shows the configuration files (not your wiki) added to your GitHub site.  Note how the README.md is displayed`
* The reason why it says yesterday is that the files found inside of the Docker01 repository were made yesterday, but it was pushed today

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c3703261-8e80-4623-a2d9-6e70ef849fc2)

***

## Git clone

### Once pushed, you can always recover files deleted locally by doing a git checkout.  Delete the README.md file from the local repo on docker01.

***

## `Deliverable 2.  Provide a screenshot similar to the one above`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/53171f31-8f5a-48ed-8cf1-d7d10e23d10f)

***

## Git on Windows

### Install the 64-bit version of Git on mgmt01 using defaults.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/37ee4f82-47bd-4db4-bff7-6c0bbc933b99)

***

## Clone your repo on mgmt01

### Find and execute git-bash, and then clone your repo in much the same way as you did on docker01.

Git for Window Release notes: C:\Progam Files\Git\ReleaseNotes.html

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a42748ea-25d7-43ad-8a14-0e75d265c6e4)

***

## Modify your repo 

### Create a mgmt01 directory with a README.md file with some arbitrary content.

* cd ~/Desktop/Soph-Spring-SYS-265-System-Admin-II 

* Check hostname > `hostname`

* mkdir mgmt01

* cd mgmt01

* echo hostname >> README.md

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5c86e68b-b346-44bd-88c2-ee34055d6f9d)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/0b4f3587-ff0d-4062-86aa-36c0cd011890)

* git add .

* git commit -m "added a readme"

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8aba3bdb-879e-4438-b0ae-5d1f4ec02b14)

* git push

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e35ee0d5-d883-4fa0-9282-dde3aaaed82d)

### You may notice that git is caching your credentials on Windows.  It also grabs your username and assumes an email.

***

## `Deliverable 3.  Screenshot similar to the one below`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/5974de89-783c-463a-b170-0ce24a43c0db)


***

### Oops ... the intent was to put the actual hostname in the README file.  Figure out the correct use of echo to make that happen.  

* ehco $(hostname) >> README.md 



*** 

## `Deliverable 4.  Re-commit with the comment, “oops”, and push.  Provide a screenshot similar to the one below.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8bb5848f-9685-47c5-83be-c22c2bfca89d)

***

## Git pull

### Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01.  Let's sort that out.

***

## `Deliverable 5.  Provide a screenshot similar to the one below, that shows README.md being pulled.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a76ecbe6-967e-49b3-98b9-c13db8bcc8ca)

***
***
***
***

# `Part 2.  Hardening SSH`

### Clone your tech journal to web01. You will need to install git.

### Let's organize our local repository a bit and then push the changes up to github.  We are going to create a few directories and a shell script called secure-ssh.sh

### Note: Though the screenshot below refers to CentOS, docker01 is actually running on Ubuntu if you want to make the change in directory name.  The script should work on both CentOS and Ubuntu; though on Ubuntu, you do not need to disable root ssh (that is done already).

***

## Head to web01 using PuTTY

### Then install git and clone the repository 

```
sudo yum install git

sudo git clone https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/4c90362f-23b4-409f-91be-5f1886d71545)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/6f26275d-a155-4b0c-92b7-302b252e22aa)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/a00f6274-28ba-40d2-b388-3e52865343e2)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/c9e9a065-234d-4312-986d-532d7a3ae99c)

### Then Add, commit, and push (with sudo)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/d57997a6-6a7c-4ac0-b29e-f243e38e068d)

***

## `Deliverable 6.  Provide a screenshot that shows your submitted secure-ssh.sh file`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/e7923d55-e747-4845-ab65-72f38efb5703)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/8f72c406-9a22-4293-9017-f1d635da8c19)

***

## RSA keypair

## Note: if I see a private key in your repo, you will get a 0 on this assignment.

### Create an RSA Keypair on web01, with no passphrase required.  Copy the `PUBLIC` key to the local repo, see the last two lines.

### `Make sure to be in the /linux/public-keys directory` 

```
ssh-keygen -t rsa -C "sys265"

sudo cp ~/.ssh/id_rsa.pub .
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b390ba15-05cc-4d80-8ba5-b07d1ec075d4)

### Now add, commit and push your web01 modifications.  

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/970b432e-ef69-4a7a-b891-952cb97a1e35)

***

## `Deliverable 7. Provide a screenshot similar to the one below that shows your public key on github.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/ac21811f-870e-48f9-af1d-8bc59a73d8b3)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/89571902-df30-4ff8-8daf-762c374e3810)

***

## Hardening Script

### On `docker01`, pull to synchronize your repo.

```
cd Soph-Spring-SYS-265-System-Admin-II

git pull
```

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/f264f26b-8565-4eab-949b-781a5da71455)

### The following screenshot shows the manual creation of a user that can only login via RSA Private Key. You are going to need to figure out how to create such a user using a `script`. In this case, SYS265 is the created user.

### This is also done in docker 

```
sudo useradd -m -d /home/sys265 -s /bin/bash sys265

sudo mkdir /home/sys265/.ssh

sudo cp SYS265/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys

(The one above wasn't working so I got rid of SYS265 - and then it worked)

sudo chmod 700 /home/sys265/.ssh

sudo chmod 600 /home/sys265/.ssh/authorized_keys

sudo chown -R sys265:sys265 /home/sys265/.ssh

```

### Now test your manual configuration `web01->docker01`.

***

## `Deliverable 8.  Provide a screenshot, showing the passwordless login.`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/b9e0ac96-9101-4eb8-a13a-490015bd995d)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/1e64eb83-3da7-4524-a550-b175ef575bb5)

***

## Modify your secure-ssh.sh script to do the following:

### Using a passed parameter for username such as ./secure-ssh.sh testuser12, create a passwordless user such that the user with the associated private key on web01 can login without password. 

### Root should `not` be able to login (see the "PermitRootLogin setting in sshd_conf).  Note, docker01 is Ubuntu and this is already the case. For this lab, you get a pass on this.  Were this a CentOS server, you would need to fix that.

### [script that is going to be used](https://github.com/savannahc502/SavC-TechJournal-SYS265/blob/main/SYS265/linux/centos7/secure-ssh.sh) Thanks to Savannah Ciak!

### Through Docker, enter the linux directory and create a secure-ssh.ssh file. Then use the script above and enter it into the file.

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/97b31c65-b70f-49f8-87a8-960b1ec20d32)

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/d9921ad8-8182-4221-89b2-c0a307e09a88)

### use the command to execute the .sh file (had trouble here but Savannah's github added script04 to the end of the command)

```
sudo ./secure-ssh.sh script04

exit
```

***

## `Deliverable 9.  Cat the script syntax, show a test running of your script on docker01, and the passwordless ssh login from web01 (similar to the one above).`

![image](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/assets/113251856/156e0c3b-9769-479d-81a3-992fdaa4eb16)


***

## `Deliverable 10.  Provide a direct link to the updated secure-ssh.sh file on github.`

### [Link to my updated secure-ssh.sh file can be found here](https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II/blob/main/linux/centos7/secure-ssh.sh)