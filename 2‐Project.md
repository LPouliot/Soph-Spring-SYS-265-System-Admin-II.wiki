# Docker - Project

### Your job will be to configure docker and docker-compose to build a project of your choice

## Constraints
* Not a Wiki
* Has multiple component such as web and database containers
* You have customized the docker compose file

## Example:  Use Docker to build a source code repository that has an nginx web server as a front end and a subversion source code repository as a backend.

## Deliverables

* 1. A github based build document showing all those steps you took to deploy, configure and use your dockerized application with links to your specific docker configuration files.  Provide a link.

* 2.  A demo video that shows your dockerized application running and accessible via a client system like mgmt01 or wks01 ([Sample Deliverable Video](https://drive.google.com/file/d/1y0zFqpRDh5csbTMghFXnhUjj98EYAgaU/view?usp=sharing)).  Provide a Google Drive link.

### Resources

*  [A Beginner’s Guide to Understanding and Building Docker Images](https://jfrog.com/devops-tools/article/understanding-and-building-docker-images/)

***

# Docker Project - Survey/Feedback System

### Holds a Frontend and Backend structure for the web application. Frontend works with the user interface and the backend works with the server.  

### API server is included for the web application and database interaction along with user authentication including task management.   

### Create a File Structure that has frontend, backend, and database directories. Inside will be files that work with user authentication, making a survey, tracking, and then producing a result. 

### What it should look like in the end 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c6d22cd4-e694-4c5e-9ed5-affd5b7397f0)


### Created a SFsystem directory for the System Feedback System directories
* mdkir to add
* rmdir to remove 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/48d4a2d3-ca51-4551-8f55-02f23633fb5c)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/9580fffa-0684-474f-b72b-95b9d8440ebb)

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/aa4e4c90-e1dd-4bf4-8a85-3dfa30546709)

### Enter the frontend directory and create the first Dockerfile as a txt file. This will contain instructions for setting up the environment for the front-end application, such as installing dependencies, copying files, and specifying the base image for Node.js/Express or Django/Flask applications.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/4d83369e-b6a8-4b87-af6b-4822e9734954)


### Enter the backend directory and create the second Dockerfile (txt file). This file works the same as the first Dockerfile but for MySQL or PostgreSQL.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/497ca758-717b-4118-a460-aa09757b25b8)


### Staying in the backend and app directory, create a main.py file that will hold the application code for the web application. The Flask framework in Python will be used in this file and will work with the survey functions for this project.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/d22bb510-6af8-4fcc-8f12-dd3adc106010)


### Still in the backend/app directory, add a requirements.txt file. This is used for Python to gather needed applications in libraries, for this the application Flask is getting grabbed since it is needed for the project to run. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/17f9d498-9427-4468-bcc6-ecc1107e7f31)

### Now enter the database directory and create another Dockerfile. PostgreSQL will be added through this file to create a base image instead of MySQL just for experimenting and seeing how this type functions. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c1233de9-93dc-463f-b5ab-92e337257866)

### Exit out of the directory and into the SFsurvey one to create a docker-compose.yml file. This holds how many containers that will be used in the application, which are frontend, backend, and database. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/10f9bf0f-a046-40e3-add9-e6d5ed57a0ac)

### Go into firewall and make sure that there are the right ports needed for the project to run. Do this in the SFsystem directory  
* sudo ufw status
* sudo ufw allow (port)
* sudo ufw reload

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/c527d39a-2eb3-43c3-87db-eb63d3c5822b)


### Make sure to be in the SFsystem directory and start the containers 


***

***

***

***


### 6. Open your web browser and access your Nginx container using the URL http://your-server-ip. You should see the Nginx test page.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b3f4637c-242d-4f1c-8c49-4c074d553bcb)


![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/9990d7d2-c8b4-4955-8da6-eb3716e7418d)


