# SYS265-Lab04 / Linux Containers

## [Google Lab](https://docs.google.com/document/d/1I9yxVuDXt4dsi5-8ooE6Nc699ajkBWTmorOPkd6VkqY/edit#heading=h.eg7466vyxphj)

***

# `Lab | Containerization with Docker`

## Don't forget to add the VM to WAN and set a Snapshot!

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ff1fab10-b9ca-41d2-b088-15ad1944fe67)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ac81a47d-1783-43fa-9b15-bd9dbb121efe)

## `New VM: docker01`

* IP Address: 10.0.5.12

* Hostname: docker01-lily

### This may prove more interesting than first expected, since your docker system is running Ubuntu 20.04 cloud server.  

## You will need to figure out how to use:
* netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* manually update the hostname
* the hosts file

### The password to first get in is:
* user - champuser
* pass - Ch@mpl@1n!22

### The resource I used here was Miranda Pagarelski's Github If I was unsure what to do. It can be found [here](https://github.com/mirpag/Tech_Journal/wiki/Docker#configure-static-ip-address)

### Change your directory to /etc/netplan

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c1ab7c14-2db5-484a-9072-d23c217180fd)

### Edit the file 00-installer-config.yaml using vi

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/76276667-bd0b-4582-bce4-1cf5abaab794)

### This adds the IP address, default gateway, and DNS server
* Note: DHCP is a Client/Server protocol which allows network hosts to automatically receive an IP address allocation from a DHCP Server. We want to make our own so set it as false 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/227517c0-4cb7-4f12-8585-0fe1542e129e)



### Things to do as well just via Ubuntu and not CentOS:
* Network system, 
* DNS records, hostname, 
* domain suffix, 
* named sudo user, 
* disable remote root SSH

### Note: Ubuntu has different groups for admins than CentOS. `(Hint: use the id command as champuser to figure out what groups your named admin should be in)`


### `Deliverable 1.` Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. 


***

## `Install Docker`

### Follow the instructions for steps 1-3 on [Digitalocean.com Community - How To Install and Use Docker on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)


### `Deliverable 2.` Confirm the Docker Service is running and provide a screenshot similar to the one below:


### `Deliverable 3.` Confirm that your sudo user can access and print out version information using a screenshot similar to the one below


***

## `Docker Hello-World`

### `Deliverable 4.` After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? 


***

## `Install Docker-Compose`

### Complete Step 1 in the following [instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) to install docker-compose.


### `Deliverable 5.` Provide a screenshot similar to the one below that shows the docker-compose version.


***

## `Hello SYS265`

### The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

### `Deliverable 6.` Provide a screenshot similar to the one below showing your "Hello Message":


### You can list the downloaded images on docker01 via the following command.


***

## `Docker Arch Linux Container`

### The following commands will:
1. Print out the current version of Ubuntu on docker01.
2. Print out the current version of docker01's linux kernel.
3. Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
4. Print out the kernel being used by the Ubuntu container.


### `Deliverable 7.` Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?


*** 

## `Docker Web Application`

### The following command will pull down the image, application and dependencies associated with a simple python web application.


### `Deliverable 8.` Research the docker run command.  What does the -d and -P mean?

***

## `Docker Networking`

### Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.


### We will call this “PortX” since we are rather creative. 


### Docker has configured packet forwarding on your base OS.  In this case, traffic destined to host port PortX/tcp will be sent to the containerized application listening on 5000/tcp.  You will need to allow the port (49153/tcp in this case) that shows up in docker ps through your firewalld firewall and reload.


### `Deliverable 9.` Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)


### Stop the testapp.

***

## `Dockerized Wordpress`

### In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

### Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image.Tip: There are plenty of related sites to achieve this.

### Tip: 💣Typing a docker-compose.yml file by hand can be an exercise in frustration if this is the first time you've done it.  The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong.  Absolutely never use a tab.  Figure out how you can copy paste into a file.


### `Deliverable 10.` Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.






