# Task-1
#  Application

```
1. Simple frontend + backend app
2. Use one database (MySQL / MongoDB / Influx DB)
3. App must connect to the database successfully
```

### Step 1: launch an ec2 instance
- name the instance of your own

![](t%201.1.png)

- select the AMI amazon linux

- select the key-pair which you have created

![](t%201.2.png)

### Step 2: use the following commands to install webserver,database,php etc.

### 1. if we don't want to give individual command to install the webserver,database,php then we can use shell scripting
(shell scripting- write all the commands you want to run on server in one file and the run that file so all the xommands will run)
```
use command- sudo vim LEMP.sh
and write all the commands in it
```
![](t%201.3.png)

### 2. to run the file use
```
./LEMP.sh or source LEMP.sh or bash LEMP.sh

### Now go to the default directory of nginx webserver

 using- cd /usr/share/nginx/html
 ```
 ### 3. use command-
 ```
  sudo vim signup.html
   (Frontend code)
   ```
copy the code and paste it in the file or you can clone it from git

![](t%201.6.png)

### 4. use command-
```
 sudo vim submit.php (Backend code)
 ```
copy the code and paste it in that file or you can clone it from git

![](t%201.7.png)

### Step 3: Database

```
- use command- sudo mysql

- when you enter in mysql then

 1. give the password to the database 
 ### using- alter user username@servername identified by "password";

## note(";" is mandatory after every command otherwise you will get error)
 (eg. alter user root@localhost identified by "root";)

 2. command- create database "database name";
 (eg. create database FCT;)

 3. command- use FCT;

 4. create table users(id int primary key auto_increment, name varchar(100), email varchar(100), website varchar(100), comment varchar(100), gender varchar(6));
 ```
 ![](t%201.8.png)

 ### Step 4: To connect the backend data and database we have to use a connector

 ```
 sudo yum install php8.4-mysqlnd.x86_64
 ```
 ![](t%201.9.png)

 ### Step 5: Restart all the services nginx.mariadb,php-fpm

 ### Step 6: using public ip run it on browser and fill the form 

 ![](t%201.10.png)

 ### Step 7: after clicking on submit button the data will store in the database 

 ![](t%201.11.png)

### now give the several entries and check in the database you will see the data is already fill in the tabulur formand in organised format

![](t%201.12.png)


# Task-2

#  Docker

```
1. Create Docker file(s)

2. Run app using Docker containers

3. Expose required ports

4. Ensure containers auto-start on reboot
```
### Technologies Used
```
1. AWS EC2 (Amazon Linux)
2. Docker
3. Docker Compose
4. PHP (Backend)
5. MySQL (Database)
6. Apache Web Server
```

### Step 1: Launch AWS EC2 Instance
```
1. AMI: Amazon Linux 2 / Amazon Linux 2023

2. Instance Type: t2.micro

3. Security Group Inbound Rules:

SSH – Port 22
HTTP – Port 80
MySQL – Port 3306 (optional, for testing)
```
![](t%202.1.png)

### Step 2: Install Docker on Amazon Linux
Update system :
```
sudo yum update -y
```
Install Docker :
```
sudo yum install docker -y
```
Start and enable Docker :
```
sudo systemctl start 
docker
sudo systemctl enable docker
```

Add user to Docker group :
```
sudo usermod -aG docker ec2-user
newgrp docker
```
Verify installation :
```
docker --version
docker ps
```

### Step 3: Install Docker Compose (Manual Method)

Amazon Linux does not support docker-compose-plugin via yum, so Docker Compose is installed manually.

Download Docker Compose :
```
sudo curl -L "https://github.com/docker/compose/releases/download/v2.27.0/dockercompose-
linux-x86_64" -o /usr/local/bin/docker-compose
```
Verify :
```
docker-compose --version
```
![](t%202.2.png)


### Step 4: Create Project Directory

```
mkdir task2-docker-app
cd task2-docker-app
mkdir app
```
![](t%202.3.png)


### Step 5: Create Application File (PHP)

Create PHP file using vim :
```
<?php
$host = getenv("DB_HOST") ?: "db";
$user = getenv("DB_USER") ?: "root";
$pass = getenv("DB_PASS") ?: "rootpass";
$name = getenv("DB_NAME") ?: "studentdb";
$conn = new mysqli($host, $user, $pass, $name);
if ($conn->connect_error) {
die("Database connection FAILED: " . $conn->connect_error);
}
echo "<h2>Database Connected Successfully!</h2>";
?>
```

### Step 6: Create Dockerfile
```
vim Dockerfile
```
```
FROM php:8.2-apache
RUN docker-php-ext-install mysqli
COPY app/ /var/www/html/
EXPOSE 80
```

### Step 7: Create docker-compose.yml

```
vim docker-compose.yml
```
```
version: "3.9"
services:
web:
build: .
container_name: php_web
ports:
- "80:80"
environment:
DB_HOST: db
DB_USER: root
DB_PASS: rootpass
DB_NAME: studentdb
depends_on:
- db
restart: always
db:
image: mysql:8.0
container_name: mysql_db
environment:
MYSQL_ROOT_PASSWORD: rootpass
MYSQL_DATABASE: studentdb
volumes:
- mysql_data:/var/lib/mysql
restart: always
volumes:
mysql_data:
```

### Step 8: Build and Run Containers
```
docker-compose up -d --build
```
Check running containers :
```
docker ps
```
![](t%202.4.png)


### Step 9: Test Application

From EC2 :

```
curl http://localhost
```
From browser :

 http://<EC2_PUBLIC_IP>

 ![](t%202.6.png)

 ### Step 10: Auto-start Containers on Reboot

Docker service enabled :
```
sudo systemctl enable docker
```

Test :
```
sudo reboot
```
After reconnect :
```
docker ps
```
![](t%202.5.png)


![](t%202.6.png)


# Task-3
#  AWS EC2 Deployment
```
1.Launch EC2 

(cost-optimized: t2.micro / t3.micro)

2. Install Docker

3. Run containers on EC2

```

## Step 1. Create ec2-instance

![](t%203%20.1.png)

## step 2. install docker

```
sudo apt install docker.io
```
![](t%203.2.png)

## step 3. start and enable the docker

```
# sudo systemctl start docker

# sudo systemctl enable docker

```
![](t%203.3.png)

## step 4. create a default directory 

```
# mkdir projects
# cd projects
# clone the app
# go inside app by cd
```
![](t%203.4.png)

## step 4. create a docker file

```
vim docker
```
![](t%203.5.png)

## step 5. create image from existing docker file

```
docker build -t java-app
```
![](t%203.6.png)

## step 6. Run the docker container
```
docker run java-app
```
![](t%203.8.png)


# Task-4
#  Application Access

```
Access app via:
o Elastic IP or
o EC2 Public IP
o (Optional) Route 53 domain
```

## step 1. create an ec2 instance and install apache webserver

![](t%204.1.png)

## step 2. start and enable the apache webserver

```
sudo systemctl start apache2

sudo systemctl enable apache2
```
![](t%204.2.png)

## step 4. Hit the public ip on browser

![](t%204.4.png)

## step 5. use the elastic ip for access

![](t%204.6.png)

## step 6. allocate an elastic ip to the instance 


## step 7. hit the elastic ip on browser

![](t%204.7.png)


# Task-5 
# Load Balancer & Auto Scaling

```
1. Configure Application Load Balancer (ALB)

2. Attach Auto Scaling Group (ASG)

3. Scale based on CPU utilization
```

## Steps :

## 1. Launch Template

## Launch 3 templates i.e Home-LT,Laptop-LT,Mobile-LT

### - Name the template
### - use your own AMI or by quick start you can make a template by writing a user data script
### - Launch the template

![](t%205.1.png)

![](t%205.2.png)

![](t%205.3.png)

![](t%205.5.png)


## 2. Create Auto Scaling Group (ASG)

### 1. Home-ASG
### - Name the autoscaling group and select the template

![](t%205.6.png)

### - Select atleast two availibility zones

![](t%205.7.png)


### - give the instances capacity
```
### Desired,Min,Max
### As the Home-ASG is static ASG so you don't need to change the number so
### 1. Desired= 2
### 2. min= 2
### 3.max= 2
```

![](t%205.8.png)


### As this is static ASG then you have to choose no scaling policy

![](t%205.9.png)



### 2. Laptop-ASG
```
### To create Laptop-ASG follow the ateps which we use to create Hme-ASG 
### But you have to make one change as this is Dynamic ASG then we have to set different instance capacity i.e 
### 1. Desired= 3
### 2. Min= 2
### 3. Max= 7
```

![](t%205.10.png)


### AS this is Dynamic ASG then we have to select "Target tracking scaling policy"
```
- Scaling policy name 
- Metric type
- Target value
```


### 3. Mobile-ASG
```
### To create Mobile-ASG follow all the steps which we use to create Mobile-ASG as this ASG also Dynamic but it is schedule
```

### Schedule autoscaling group :
```
You create a scheduled action that tells the ASG to adjust the number of EC2 instances at a specific time. This is useful when you know in advance when traffic will increase or decrease.
```

### Create a Schedule action :
```
- Name the schedule action- big billion sale 

- give the capacity for instances

 1. Desired= 8
 2. Min= 2
 3. Max= 15
 - select the recurrence

 - by selecting the cron you can customize your own date,time when you want to increse or decrease the instances

 - the order cron is minute,hour,date,month,day of week

 - Then give th end date and time 

 ```

 ![](t%205.18.png)


 ## 3.Create Target Groups 

### 1. Home-TG

![](t%205.13.png)
```

- give the health check path= /
```

![](t%205.14.png)

```
- create the target group
```


### 2. Laptop-TG
```
 - follow the previous steps 
 - but you have to give helathcheck path as= /laptop/
 ```

 ![](t%205.15.png)


 ### 3. Mobile-TG
 ```
 - healthcheck path as= /mobile/
 - use previous steps to create target group
 ```


  ## 4. Attach target groups to autoscaling groups 

 ### select the autoscaling group and attach the respective target group to it
 ### 1. Mobile-ASG

 ![](t%205.17.png)
 

 ### Do the step for Home-ASG and Laptop-ASG



 ## 5. Create a Loadbalancer
 ```
 ### Create an application loadbalncer
 ```

 ![](t%205.20.png)
 ```

 ### 1. Name the Loadbalancer
 ```

 ![](t%205.21.png)
 ```


 ### 2. Select the Availibility Zones
 ```

 ![](t%205.22.png)
 ```


 ### 3. Select the Security Group
 ```

 ![](t%205.23.png)



 ### 4. Select the target group on which by default you want to visit

### 5. Now add the Listners rules 

![](t%205.24.png)
```

1. Mobile-rule
- Name the rule 
- give the path condition
```

![](t%205.25.png)
```


- Add the target group
- add rule
```

2. Laptop-rule
```
- Name the rule
- give the path 
``` 

![](t%205.26.png)


- add the targest group

![](t%205.27.png)

- add rule

### Now there will be 3 rules

![](t%205.28.png)


### now copy the Dns of application load balancer and hit on browser

![](t%205.29.png)

![](t%205.30.png)

![](t%205.31.png)

![](t%205.32.png)

![](t%205.33.png)

![](t%205.34.png)


# Task-6
# Cost Optimization

```
1. Use free-tier eligible instances
2.  Minimal resources
3.  Auto Scaling to avoid over-provisioning
```

## step 1. Create a launch template using free tier 

![](t%206.1.png)

![](t%206.2.png)

## step 2. Create an auto scaling group

![](t%206.3.png)

```
give the target tracking policy as per CPU utilization 

1. CPU >50% increase the instances

2. CPU< 50% decrease the instances

3. give the instance range
    desired= 1
    max=3
    min=1
```
![](t%206.4.png)


## step 3. now try to increase the stress upto 50% to increase the instances

![](t%206.7.png)

![](t%206.8.png)



# Task-7

# Troubleshooting (Explain)

```
1. App not accessible
2. Container running but port not reachable
3.  ALB health check failures
```

### App not accessible

### explanation : 
```
you can check the security groups

the ports which are given are wrong or right

confirm correct elastic ip or DNS name being used
```

### container running but port not reachable
### explanation : 
```
verify the container port which is expose in docker file

if running on ec2 with docker: confirm docker run -p 8080:8080 host:container mapping
```

### ALB health check failures
### explanation : 
```
confirm the health check path is correct

confirm the ports which are given

check the security groups
```

## Completed






















