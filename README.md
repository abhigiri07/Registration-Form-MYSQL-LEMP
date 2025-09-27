# Registration Form Deployment using MYSQL on EC2 using LEMP stack

This project demonstrates the deployment of a user registration form integrated with a MySQL database, hosted on an AWS EC2 instance using the LEMP Stack (Linux, Nginx, MySQL, and PHP).

## Project Objectives
* Design and develop a user registration form.

* Integrate form data with a MySQL database.

* Deploy the application on a cloud-based AWS EC2 instance.

## Prerequisites

* AWS account with EC2 access

* Key pair for SSH

* Basic knowledge of terminal commands and AWS

* MySQL and PHP experience (preferred)

## Project Setup & Deployment Steps

## Step 1: Launch an AWS EC2 Instance
Go to AWS Management Console → Search for EC2.
* Click on Launch Instance.

__Configure:__
* Enter a name for instance
* AMI: Amazon Linux 2 AMI (Free Tier eligible)
![ami](./images/img%20ami.png)

* Instance type: t2.micro
![instance](./images/instance%20type.png)

* Key pair: Create/use existing one

* Security group: Allow ports 22 (SSH) and 80 (HTTP)

* Click Launch Instance

![instances](./images/Screenshot%20(37).png)

## Step 2: SSH into EC2 Instance
```
ssh -i "your-key.pem" ec2-user@public-ip
```
## Step 3: Setup LEMP Environment
__install nginx, php and mysql:__
```
sudo yum install nginx php mariadb105-server -y
```
__Start & enable services:__
```
sudo service nginx start
sudo systemctl enable nginx
```
```
sudo service php-fpm start
sudo systemctl enable php-fpm
```
```
sudo service mariadb start
sudo systemctl enable mariadb
```
## Step 4: Create the HTML Signup Form
sudo nano /usr/share/nginx/html/index.html

Paste the following code: <a href="./index.html"> index.html</a>

* Save and exit the file.

## Step 5: Create the PHP Script to Handle Form Submission

sudo nano /usr/share/nginx/html/register.php

* Paste the following code:<a href="./register.php"> register.php</a>

* Save and exit the file.

## Step 6: Setup the MySQL Database
__Login to mysql:__
```
 sudo mysql -u root -p
``` 

__Set root password if not already:__
```
 ALTER USER 'root'@'localhost' IDENTIFIED BY 'your_root_password';
 ```
__Create a new database and table:__
```
CREATE DATABASE registration_db;
USE registration_db;
 
  CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```
## Step 7: Configure PHP to Connect to MySQL
```
sudo yum install php8.4-mysqlnd.x86_64 -y
```

## Step 8: Reload Services
```
sudo service nginx reload
sudo service php-fpm reload
sudo service mariadb reload
```
## Final Output
__Open in Browser:__
```
http://your-ec2-public-ip

```
__index.html__
![html](./images/Screenshot%20(40).png)

<br>

__register.php__
![php](./images/Screenshot%20(41).png)

__Database Records:__
![db](./images/Screenshot%20(42).png)

## Conclusion

This project demonstrates how to build and deploy a fully functional registration system on AWS EC2 using the LEMP stack (Linux, Nginx, MySQL, PHP).
