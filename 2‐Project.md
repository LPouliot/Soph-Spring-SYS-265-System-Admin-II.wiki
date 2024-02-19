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

### Complete docker-compose.yml file

```
version: "3.9"
services:
   nginx:
     build: ./nginx/
     ports:
       - 80:80
  
     volumes:
         - ./php_code/:/var/www/html/

   php:
     build: ./php_code/
     expose:
       - 9000
     volumes:
        - ./php_code/:/var/www/html/


   db:    
      image: mariadb  
      volumes: 
        -    mysql-data:/var/lib/mysql
      environment:  
       MYSQL_ROOT_PASSWORD: mariadb
       MYSQL_DATABASE: ecomdb 


volumes:
    mysql-data:
```


### Php_code Directory

**Holds a cloned git entry of the practice website referenced above**

```
git clone https://github.com/rapidcode-technologies-private-limited/php-e-commerce.git ~/docker-project/php_code/ 
```

**Holds are dockerfile that runs docker-php and my SQL**

```
FROM php:7.0-fpm
RUN docker-php-ext-install mysqli pdo pdo_mysql
RUN docker-php-ext-enable mysqli
```

### Nginx Directory 

**deafult.conf file holds information for PHP applications, such as sending requests on port 80 and looking for a specific index.html file in the php_code directory.***

```
server {  

     listen 80 default_server;  
     root /var/www/html;  
     index index.html index.php;  

     charset utf-8;  

     location / {  
      try_files $uri $uri/ /index.php?$query_string;  
     }  

     location = /favicon.ico { access_log off; log_not_found off; }  
     location = /robots.txt { access_log off; log_not_found off; }  

     access_log off;  
     error_log /var/log/nginx/error.log error;  

     sendfile off;  

     client_max_body_size 100m;  

     location ~ .php$ {  
      fastcgi_split_path_info ^(.+.php)(/.+)$;  
      fastcgi_pass php:9000;  
      fastcgi_index index.php;  
      include fastcgi_params;
      fastcgi_read_timeout 300;
      fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;  
      fastcgi_intercept_errors off;  
      fastcgi_buffer_size 16k;  
      fastcgi_buffers 4 16k;  
    }  

     location ~ /.ht {  
      deny all;  
     }  
    }
```

***Dockerfile is used to copy deafult.conf file from the nginx directory***

```
FROM nginx
COPY ./default.conf /etc/nginx/conf.d/default.conf
```

### MariaDB Container 
* Instead of working with a MariaDB directory, there will be work done with the container itself. 

**Creating a CLI, Command Line Interface session inside of MariDB to interact with the tools**

```
docker exec -it [db container id or name] /bin/sh
```

**Root User**

```
docker exec -it [db container id or name] /bin/sh
```

**Creating a New User through Root then granting privileges**
* This is updated to my User instead of the already given one. Instead of rapidcode it is Lily

```
CREATE USER 'Lily'@'%' IDENTIFIED BY "Lily123";
``` 

```
GRANT ALL PRIVILEGES ON *.* TO 'rapidcode'@'%';
FLUSH PRIVILEGES;
```

```
exit
```

**Creating an SQL called db-load-script.sql script to create a table and insert data into an already created database called ecombd, which can be found in the docker-compose.yml file. Then running the made SQL script**

```
cat > db-load-script.sql <<-EOF
USE ecomdb;
CREATE TABLE products (id mediumint(8) unsigned NOT NULL auto_increment,Name varchar(255) default NULL,Price varchar(255) default NULL, ImageUrl varchar(255) default NULL,PRIMARY KEY (id)) AUTO_INCREMENT=1;

INSERT INTO products (Name,Price,ImageUrl) VALUES ("Laptop","100","c-1.png"),("Drone","200","c-2.png"),("VR","300","c-3.png"),("Tablet","50","c-5.png"),("Watch","90","c-6.png"),("Phone Covers","20","c-7.png"),("Phone","80","c-8.png"),("Laptop","150","c-4.png");

EOF
```

```
mariadb -u root -pmariadb < db-load-script.sql
```

**Before entering the website, check the index.pfp in the php_code directory to change the username and password that was connected to the MariaDB database**

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/92067c81-ca02-46b5-a3fe-acb244580831)

### The Website 
* Enter `Docker-compose up` command to start the containers 
* Use `Docker01-(name) to enter the created PHP file using the website borrowed from the GitHub referenced above. 

![image](https://github.com/LPouliot/Sophomore-Spring-SYS-265-03-System-Admin-2/assets/113251856/b93f3cf7-1a5e-45d4-816a-b391eefbff74)




