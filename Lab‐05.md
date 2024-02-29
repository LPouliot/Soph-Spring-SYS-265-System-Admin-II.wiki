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

* https://github.com/LPouliot/Soph-Spring-SYS-265-System-Admin-II.git
* User: LPouliot
* Pass: G_____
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






