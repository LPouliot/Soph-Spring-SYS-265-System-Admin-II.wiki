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

### Things to do as well just via Ubuntu and not CentOS:
* Network system, 
* DNS records, hostname, 
* domain suffix, 
* named sudo user, 
* disable remote root SSH

### Note: Ubuntu has different groups for admins than CentOS. `(Hint: use the id command as champuser to figure out what groups your named admin should be in)`

### The password to first get in is:
* user - champuser
* pass - Ch@mpl@1n!22

### The resource I used here was Miranda Pagarelski's Github If I was unsure what to do. It can be found [here](https://github.com/mirpag/Tech_Journal/wiki/Docker#configure-static-ip-address)

### Change your directory to /etc/netplan

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c1ab7c14-2db5-484a-9072-d23c217180fd)

### Edit the file 00-installer-config.yaml using vi
* add sudo or else it will not write 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c5617abc-09b2-4c8d-9b46-17b02758dee1)

### This adds the IP address, default gateway, and DNS server
* Note: DHCP is a Client/Server protocol which allows network hosts to automatically receive an IP address allocation from a DHCP Server. We want to make our own so set it as false 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/227517c0-4cb7-4f12-8585-0fe1542e129e)

### To change the hostname, vi into /etc/hostname
* The `hostname` command displays only the hostname itself.
* The other command, `hostnamectl`, displays additional information about your computer system.
* [More information on hostnames](https://phoenixnap.com/kb/ubuntu-20-04-change-hostname)
* right now it says it's unbuntu, change that to docker01-lily

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ce6f32b0-d106-44a9-9980-c3f23bcee8b1)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/243ab60d-0b35-4d35-8fcc-d9a144fd5719)

## To add a sudo user, `adduser` will be used instead of useradd. This allows a home directory to be established. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/360c6a04-7dca-4163-8f24-425a3f34574a)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e23151e4-6cc2-4699-8ce2-039732627f6c)

### check to see what groups they are in with the `id` command

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/de5bdd38-d34d-4fcf-9265-a2a0adc63524)

### For administrator, add the user into the sudo and adm group using the `usermod` command 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b0fe673b-2f10-4c84-9041-5a3a32556a71)

### Adding sudo to lily
* [Commands found here](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-22-04-quickstart)
* Use the usermod command to add the user to the sudo group
* use the `su` command to switch to the new user account

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8e7b72b7-4a84-49c9-a6a7-0ba4bf65ef4d)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c8d2f472-2839-4041-8492-f515b924b271)

### Stay in the new lily account

### Update cloud.cfg to save the new hostname
* Open the cloud.cfg file for editing
* * `sudo vi /etc/cloud/cloud.cfg`
* Set prserve_hostname to true 
* Save the file 
* reboot the system using `sudo reboot`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/dca39465-c2fd-4e2d-820f-4f24f819c718)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ec11dfbc-18b8-4291-92e3-32519f2a3b86)


### Disable the SSH root login
* [Resorce here](https://www.ionos.com/help/server-cloud-infrastructure/getting-started/important-security-information-for-your-server/deactivating-the-ssh-root-login/)
* Open the SSH configuration file sshd_config with vi: 
* * `vi /etc/ssh/sshd_config`
* PermitRootLogin yes replace the word Yes with the word No
* Save and then reset the service 
* * `service ssh restart`

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1884c102-f029-4615-a83d-33cbcef3e095)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/089005de-2ca1-4931-a46d-8bf00886c8e0)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/339ef23c-72da-4d2f-ac8b-268320b2febe)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/219f65a2-3049-4035-841f-cbd3b8a706c2)


### Adding docker VM to the DNS 
* Both forward and reverse lookup zones

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/7fe109a2-f208-4493-90e1-ac25a72943b5)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ecee25c7-7776-446f-a121-e24e6e018d8d)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/48e4114d-015e-4209-a3b2-63cff73f5f62)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e9ae689b-a311-4027-89d1-89b29054c08c)

### `Deliverable 1.` Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a3280786-13b7-40a4-988f-6a21e735630a)


***

## `Install Docker`

### Follow the instructions for steps 1-3 on [Digitalocean.com Community - How To Install and Use Docker on Ubuntu 20.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

### [Step 1 — Installing Docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04#step-1-installing-docker)

* Update your existing list of packages

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/48331552-7ca2-4787-880e-870ca9a2ab57)


* Install a few prerequisite packages which let apt use packages over HTTPS

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5ec3ca05-8b40-4dce-a07a-4200db797c26)


* Add the GPG key for the official Docker repository to your system

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/fb7b4365-2505-4fb8-8c92-616f305842d0)


* Add the Docker repository to APT sources. This will also update our package database with the Docker packages from the newly added repo

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d8ca90cf-b4e5-4101-93c1-73882f714c42)

* Make sure you are about to install from the Docker repo instead of the default Ubuntu repo

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0db25e23-def9-477b-8601-2a289c072a16)

* You’ll see output like this, although the version number for Docker may be different. Notice that docker-ce is not installed, but the candidate for installation is from the Docker repository for Ubuntu 20.04 (focal)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/676ebec1-b4c0-46d3-8590-e69a72f23f67)

* Install Docker

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1bb73228-0946-441a-bc00-f38d6033e8dc)


* Docker should now be installed, the daemon started, and the process enabled to start on boot. Check that it’s running

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ecf27dea-c02f-4d07-989f-bb2c8c99de06)


* The output should be similar to the following, showing that the service is active and running. Installing Docker now gives you not just the Docker service (daemon) but also the docker command line utility, or the Docker client.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3e2d4373-dab8-43c7-9a57-a1383d908649)


### [Step 2 — Executing the Docker Command Without Sudo (Optional)](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04#step-2-executing-the-docker-command-without-sudo-optional)

* By default, the docker command can only be run the root user or by a user in the docker group, which is automatically created during Docker’s installation process. If you attempt to run the docker command without prefixing it with sudo or without being in the docker group, you’ll get an output like this

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2d82617b-b9b2-4370-9bd5-16950bf98a26)

* If you want to avoid typing sudo whenever you run the docker command, add your username to the docker group

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/217696d8-3581-4aac-a9ec-e9c0ec9297f7)

* To apply the new group membership, log out of the server and back in, or type the following

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c0597742-3e51-4301-9a36-71e503f34588)

* Confirm that your user is now added to the docker group

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1a144270-1ae3-4b8b-8c64-cafc3d969fe2)


### [Step 3 — Using the Docker Command](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04#step-3-using-the-docker-command)

* Using docker consists of passing it a chain of options and commands followed by arguments. The syntax takes this form

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4fafb3ee-ac0b-428d-a1f3-5647a293d10c)

* To view all available subcommands. VIEW the linked Website to see all the commands 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/303183db-dbbd-4b17-bea2-0a00df446e9c)

* To view the options available to a specific command

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/5fd894e4-f412-420d-8f31-9e883b7f2531)

* To view system-wide information about Docker

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/488e3fc5-928d-4fc8-867f-10ffb6b7b4a4)



### `Deliverable 2.` Confirm the Docker Service is running and provide a screenshot similar to the one below:

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/01d8780d-bbcb-497c-aff5-b016258d4033)



### `Deliverable 3.` Confirm that your sudo user can access and print out version information using a screenshot similar to the one below

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/e538cf16-bf2f-4993-b999-a661a99d6996)


***

## `Docker Hello-World`

### `Deliverable 4.` After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened? 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/bb3651a8-00b9-4f1a-b36d-7f19a62ed148)


***

## `Install Docker-Compose`

### Complete Step 1 in the following [instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04) to install docker-compose.

### [Step 1 — Installing Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04#step-1-installing-docker-compose)

* The following command will download the 1.29.2 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/940436cf-dcb0-4bdb-8be3-45fe37ac44fa)

* Set the correct permissions so that the docker-compose command is executable

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/823f73f7-b77e-408f-8748-0d80cfc5bd73)

* To verify that the installation was successful

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ce59666f-5383-4d6d-93a2-6bf915efdab9)

* Docker Compose is now successfully installed on your system.

### `Deliverable 5.` Provide a screenshot similar to the one below that shows the docker-compose version.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2e6f291c-1330-4bff-80ef-75f47a2352a8)

***

## `Hello SYS265`

### The following command pulls down an Arch Linux based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS265 SNOWY DAYS '' before deleting the container.

### `Deliverable 6.` Provide a screenshot similar to the one below showing your "Hello Message":

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/ebddb06f-7285-4ba4-99df-2d5ac0338d2d)

### You can list the downloaded images on docker01 via the following command.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d4e4c162-c8d3-4d6a-9dfd-86400fadd661)

***

## `Docker Arch Linux Container`

### The following commands will:
1. Print out the current version of Ubuntu on docker01.
2. Print out the current version of docker01's linux kernel.
3. Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.
4. Print out the kernel being used by the Ubuntu container.

* The kernel is a core component of an operating system and serves as the main interface between the computer's physical hardware and the processes running on it.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/50c83c9a-0012-4d15-8b96-923cf324de11)


### `Deliverable 7.` Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a25cd2ed-57da-429c-832e-7ef0dd1bfcb0)


*** 

## `Docker Web Application`

### The following command will pull down the image, application and dependencies associated with a simple python web application.

### The command was not working so I tried this one, `docker pull training/webapp` to try and pull it. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1df50b29-3a55-4ba4-bdd0-2cd5971c4576)

### Since I accidentally pulled without specifying -d and -P above, the photo below does not look the same as the lab, although using `docker ps` still allowed me to see the port number used. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/3dfe94e9-01b8-483f-9e57-0286b7e9b2f5)


### `Deliverable 8.` Research the docker run command.  What does the -d and -P mean?

* [Resource for docker commands](https://www.mygreatlearning.com/blog/top-essential-docker-commands/)
* The docker run command is used to run new container images and can run commands inside of them. -d is called "detached" mode, where the container runs in the background and independently of the terminal session. -P is used to display all ports from the container to random ports on the host. 

***

## `Docker Networking`

### Take a look at your output, you should have a data element that looks similar to the one highlighted below, but likely not the same.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/0404eac1-6d82-4880-a08a-161e3b7835a8)

### We will call this “PortX” since we are rather creative. 

### Docker has configured packet forwarding on your base OS.  In this case, traffic destined to host port PortX/tcp will be sent to the containerized application listening on 5000/tcp.  You will need to allow the port (49153/tcp in this case) that shows up in docker ps through your firewalld firewall and reload.

### Some commands to try and help and find the port number
* `docker ps` - lists containers
* `docker images` - list the images downloaded on docker

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/16c4f94f-579f-467e-9c78-f8a9bcde140f)

### Going to include port 32768 as that was specified 

### Adding new ports through the firewall in PuTTy

* [Helpful resource](https://askubuntu.com/questions/1259860/on-ubuntu-20-04-how-do-you-open-a-port-in-the-firewall)
*  use the `ufw enable` command to open ufw since it is disabled
* run sudo `ufw allow` to allow the new port 
* `sudo ufw status` to check the status of the new port
* `sudo ufw reload` to reload the ufw

### If is not running, do `ufw enable` first

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8a71268a-136d-4da0-acd9-a18486cd40b7)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d43e97b2-ce74-4088-bb98-ae0e88b592e3)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/2d093ed6-a2c5-42ed-9342-882e92c82369)

### More resources found here
* [docker run (docker container run)](https://docs.docker.com/engine/reference/commandline/container_run/)

### If ports need to be deleted 
* Use `sudo ufw status numbered` - to check the numbers of the ports
* Then `sudo ufw delete (given number) - to delete the specific port

### `Deliverable 9.` Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4a4028da-57af-486e-b09c-70d6b44f6ec2)


### Stop the testapp.
* This is how you get rid of containers 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/a4774bc2-ce48-4d6f-b6b7-cd01db13cc67)

### Since I have so many other containers that I don't need, I will be getting rid of them too. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/bc537b45-f1cd-4ac4-b242-3c5bd7d86e76)

***

## `Dockerized Wordpress`

### In this example, we will use a docker compose file (docker-compose.yml) to identify the attributes of a wordpress installation to include the operating system, software and database dependencies. We will use docker-compose (as opposed to docker run) to bring up the container.

### Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new wordpress image.Tip: There are plenty of related sites to achieve this.

### Tip: 💣Typing a docker-compose.yml file by hand can be an exercise in frustration if this is the first time you've done it.  The yml markup parsing is strictly enforced by docker-compose and is very easy to get wrong.  Absolutely never use a tab.  Figure out how you can copy paste into a file.

## Installing Docker-Compose 

##  [Step 1 — Installing Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04#step-1-installing-docker-compose)

### The following command will download the 1.29.2 release and save the executable file at /usr/local/bin/docker-compose, which will make this software globally accessible as docker-compose

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/1a68b60e-c868-4cb5-b237-10e664aad217)

### Set the correct permissions so that the docker-compose command is executable

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b882e0f2-901d-48e9-a182-776b10059a26)

### To verify that the installation was successful

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/870ae465-f1e2-4b0e-bb6f-75a8c7650740)

## [How To Install WordPress With Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose)

## [Step 1 — Defining the Web Server Configuration](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose#step-1-defining-the-web-server-configuration)

### create a project directory for your WordPress setup. In this example, it is called Wordpress. Then navigate to the directory

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/544b0b59-0a5c-41e0-8cdf-6a601a9776ee)


### make a directory for the configuration file. Open the file with Vi

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/984b8f90-6d87-4b81-b3e4-4f745aee7465)

### In this file, add a server block with directives for your server name and document root, and location blocks to direct the Certbot client’s request for certificates, PHP processing, and static asset requests.

### Add the following code into the file. Be sure to replace your_domain with your own domain name. More information on certain areas in the file can be found in the resource. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d88aff67-378f-4b68-9274-18e6b9ead2d6)


## [Step 2 — Defining Environment Variables](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose#step-2-defining-environment-variables)

### database and WordPress application containers will need access to certain environment variables at runtime for your application data to persist and be accessible to your application.
* Rather than setting all of these values in your Docker Compose file — the main file that contains information about how your containers will run — set the sensitive values in an .env file and restrict its circulation.

### In your main project directory, ~/wordpress, open a file called .env

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f46a9420-a585-4b03-8b02-7ce9e710c833)

### Add the following variable names and values to the file. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8906b1fa-3758-4f13-9b66-ce637951fbab)


###  ensure that it is included in your project’s .gitignore and .dockerignore files. This tells [Git](https://www.digitalocean.com/community/tutorials/__https://www.digitalocean.com/community/tutorials/how-to-use-git-a-reference-guide__) and Docker what files not to copy to your Git repositories and Docker images

###  initialize your current working directory as a repository with git init. Then create and open a .gitignore file. Add .env to the file

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/fddee8a4-c66b-4885-88b6-c4c35c3029ab)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/cc8ead05-b0f3-4ea1-93fe-6dac8d7d9b53)

### good precaution to add .env to a .dockerignore file, so that it doesn’t end up on your containers when you are using this directory as your build context. Open the file and add .env. You can optionally add files and directories associated with your application’s development

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/762df253-630d-497e-8e2f-d035fafd7e5f)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/952bc9fc-2f5f-45e9-992d-33895fc73e2c)

## [Step 3 — Defining Services with Docker Compose](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose#step-3-defining-services-with-docker-compose)

### docker-compose.yml file will contain the service definitions for your setup. A service in Compose is a running container, and service definitions specify information about how each container will run.
* Using Compose, you can define different services to run multi-container applications since Compose allows you to link these services together with shared networks and volumes. 
* This will be helpful for your current setup since you will create different containers for your database, WordPress application, and web server. You will also create a container to run the [Certbot client](https://www.digitalocean.com/community/tutorials/__https://certbot.eff.org/__) to obtain certificates for your webserver.

### To begin, create and open the docker-compose.yml file. Then add the following code found in the instructions. More about the code can be found in the resource. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/f4e8dc92-a2c4-4021-9aa8-d2ee342629b0)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/8eb71d44-d31e-4b59-9ca2-6f97c3ea8cd1)

### Below your db service definition, add the definition for your WordPress application service. In the same yml file. More information can be found in the resources 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/86ff9f36-4524-4c8c-86ea-c0aa27cab152)

### Next, below the wordpress application service definition, add the following definition for your webserver Nginx service. In the same yml file. More information can be found in the resources

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/46184f7c-f7a4-4d46-b708-91dcdc52b9f8)

### Finally, below your webserver definition, add your last service definition for the certbot service. Be sure to replace the email address and domain names listed here with your information. In the same yml file. More information can be found in the resources

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d0b56098-a95f-4e99-bf6c-26e149941dbd)

### Below the certbot service definition, add your network and volume definitions

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b0fc2891-2ad1-429b-8f1a-3d2153d411c9)

### [Step 4 — Obtaining SSL Certificates and Credentials](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose#step-4-obtaining-ssl-certificates-and-credentials)

### Start your containers with the [docker-compose up](https://www.digitalocean.com/community/tutorials/__https://docs.docker.com/engine/reference/commandline/compose_up/__) command, which will create and run your containers in the order you have specified. By adding the -d flag, the command will run the db, wordpress, and webserver containers in the background

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/9029847d-a434-47f7-80f2-fb93ae99d4df)



### `Deliverable 10.` Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address. In the same yml file. More information can be found in the resources







