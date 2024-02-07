# SYS265-Lab04 / Linux Containers

## [Google Lab](https://docs.google.com/document/d/1I9yxVuDXt4dsi5-8ooE6Nc699ajkBWTmorOPkd6VkqY/edit#heading=h.eg7466vyxphj)

***

# `Lab | Containerization with Docker`

## `New VM: docker01`

* IP Address: 10.0.5.12

* Hostname: docker01-lily

### This may prove more interesting than first expected, since your docker system is running Ubuntu 20.04 cloud server.  

## You will need to figure out how to use:
* netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* manually update the hostname
* the hosts file

### Things to do as well just via Ubuntu and not CentOS:
* Network system, 
* DNS records, hostname, 
* domain suffix, 
* named sudo user, 
* disable remote root SSH

### Note: Ubuntu has different groups for admins than CentOS. `(Hint: use the id command as champuser to figure out what groups your named admin should be in)`


## `Deliverable 1.`  
### Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. 


***

## Install Docker

### Follow the instructions for steps 1-3 on [Digitalocean.com Community - How To Install and Use Docker on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)


## `Deliverable 2.`  
### Confirm the Docker Service is running and provide a screenshot similar to the one below:


## `Deliverable 3.`  
### Confirm that your sudo user can access and print out version information using a screenshot similar to the one below


***

## Docker Hello-World

### `Deliverable 4.`  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? 


***

## Install Docker-Compose

### Complete Step 1 in the following [instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) to install docker-compose.


## `Deliverable 5.`  
### Provide a screenshot similar to the one below that shows the docker-compose version.


***

## Hello SYS265

### The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

## `Deliverable 6.` 
### Provide a screenshot similar to the one below showing your "Hello Message":


### You can list the downloaded images on docker01 via the following command.


***

## Docker Arch Linux Container

### The following commands will:
1. Print out the current version of Ubuntu on docker01.
2. Print out the current version of docker01's linux kernel.
3. Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
4. Print out the kernel being used by the Ubuntu container.


## `Deliverable 7.`  
### Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?
