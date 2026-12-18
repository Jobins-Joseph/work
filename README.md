Create an EC2 instance 
Use AMI: Amazon Linux 

Access with MobaXterm 
Upload the project file on amazon Linux
push the application file to GitHub and clone it into your machine
  
Install maven 
# sudo yum install maven -y 
# mvn -version

Install Docker
#sudo yum install docker -y

install docker-compose
#sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

or

#sudo yum install docker-compose -y


Install mysql 
# sudo dnf install https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm -y 
# sudo dnf install mysql-community-server -y 
# sudo systemctl start mysqld 
# sudo systemctl enable mysqld 
# sudo systemctl status mysqld 


Get the temporary MySQL root password 
# sudo grep 'temporary password' /var/log/mysqld.log 

Login: 
# mysql -u root -p 


Then change the root password: 
ALTER USER 'root'@'localhost' IDENTIFIED BY 'YourNewPassword@123'; 

Create your Spring Boot database 
CREATE DATABASE springdata; 

Edit password on file: 
# cd work/springbootJdbcBatch31/src/main/resources/ 
# vim application.properties 
# cd 
# cd work/springbootJdbcBatch31 
# mvn clean package 

create a Dockerfile using eclipse-temurin:17-jdk as base image
also create docker-compose.yml file

build and run the Dockerfile
#docker build -t work .
(dockerimage name is work.use this in docker-compose.yml)
#docker run -d -p 8080:8080 work
(allow 8080 in inbound rules of the machine)

Access the webpage using the public-ip/portno



