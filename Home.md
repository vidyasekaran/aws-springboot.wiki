Welcome to the aws-springboot wiki!

Deploying a Spring Boot Application on AWS Using AWS Elastic Beanstalk
https://aws.amazon.com/blogs/devops/deploying-a-spring-boot-application-on-aws-using-aws-elastic-beanstalk/

Had to ./gradlew bootJar instead of ./gradlew bootRepackage to get jar file in 
/home/vidguru/gitsrc/gs-accessing-data-rest/complete/build/libs/gs-accessing-data-rest-0.1.0.jar

Deploying a Spring Boot Application on AWS using EC2 and RDS
https://mydevgeek.com/deploying-spring-boot-application-aws-using-ec2-rds/

sudo mysql --password

Depoly app to EC2 server  - provide local key name you generate from aws 
I created the jar from project folder and scped to EC2 
local project is - /home/vidguru/gitsrc/spring-boot-REST/spring-boot-part1
JAR File local is - /home/vidguru/gitsrc/spring-boot-REST/spring-boot-part1.jar

Once done ssh into EC2 by
ssh -i "~/Downloads/pizza-keys.pem" ec2-user@54.201.81.72

and run below command

nohup java -jar spring-boot-1.0-SNAPSHOT.jar &

scp -i ~/Downloads/pizza-keys.pem ./spring-boot-part1.jar ec2-user@54.201.81.72:/home/ec2-user/spring-boot-part1.jar


#scp -r -i ~/Downloads/pizza-keys.pem ./pizza-luvrs-master ec2-user@34.214.26.198:/home/ec2-user/pizza-luvrs

worked...
cd /home/vidguru/gitsrc/spring-boot-REST
[vidguru@guru spring-boot-REST]$ scp -r -i ~/Downloads/pizza-keys.pem ./spring-boot-part1 ec2-user@54.201.81.72:/home/ec2-user/spring-boot-part1

Install Oracle in EC2
https://blog.knoldus.com/2017/02/08/installing-latest-oracle-jdk-on-linux-ec2-instance-centos/



To Ssh into AWS EC2
ssh -i "mydevgeek.pem" ec2-user@ec2-**********.us-west-2.compute.amazonaws.com





Refer below 
https://mydevgeek.com/deploying-spring-boot-application-aws-using-ec2-rds/


