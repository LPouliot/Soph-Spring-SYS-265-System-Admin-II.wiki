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

# Docker Project - PHP Web App with Docker Compose, Nginx, and MariaDB

### Resources Used:
* [PHP](https://www.php.net/) for the web application (frontend)
* [Nginx](https://www.nginx.com/) for the web server (backend)
* [MariaDB](https://mariadb.org/) for the database 
* [Database](https://github.com/rapidcode-technologies-private-limited/php-e-commerce) used for the PHP web application
* [Resource](https://medium.com/@tech_18484/deploying-a-php-web-app-with-docker-compose-nginx-and-mariadb-d61a84239c0d) used to help with the process

### Both docker and docker-compose are used to deploy the PHP web application.

### Directory Tree Layout

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/be960cb9-72c2-4155-a9b2-9c503f0d05b6)

### Php_code directory
* Holds a cloned git entry of the practice website referenced above 
```
git clone https://github.com/rapidcode-technologies-private-limited/php-e-commerce.git ~/docker-project/php_code/ 
```

* Holds are dockerfile that runs docker-php and my SQL 
```
FROM php:7.0-fpm
RUN docker-php-ext-install mysqli pdo pdo_mysql
RUN docker-php-ext-enable mysqli
```



*** 

### 6. Open your web browser and access your Nginx container using the URL http://your-server-ip. You should see the Nginx test page.

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b3f4637c-242d-4f1c-8c49-4c074d553bcb)


