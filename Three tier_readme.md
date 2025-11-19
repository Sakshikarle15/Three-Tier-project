# __Three Tier Application Project__
## Introduction
In this project, the application is divided into three logical 
layers:
* Presentation Tier: Represent user interface, typically served by a web server like Nginx
or Apache.

* Application Tier: Backend logic that handles requests from users, often
hosted on an application server like Tomcat.

* Data Tier: Database where the data is stored and retrieved
  
  ![wel](./img/three%20Tier.jpg)

This architecture is secure and scalable because each tier can be managed
independently, and the private subnets prevent unauthorized access to sensitive
resources like the database.

## Learning Objectives
1. Understand the structure and working of 3-Tier Architecture.  
2. Design and configure a custom VPC with public and private subnets.  
3. Implement key AWS Networking components – Internet Gateway, NAT Gateway, and Route Tables.  
4. Deploy a web server, application server, and database server across different tiers.  
5. Secure resources by applying proper subnet isolation and routing rules.

### 1 AWS Environment Setup:

 #### Step 1: Log into AWS  

 * Use your login credentials to access the AWS management console

#### Step 2: Create a VPC
* Go to the vpc service and create a new vpc
![wel](./img/crvpc.png)
* Name it three-tier-vpc and allocate CIDR range e.g,10.0.0.0/16
![wel](./img/vpc.png)
![wel](./img/vpc-cidr.png)

#### Step 3: Create Subnets 
* Inside the vpc, create three subnets:
  
1. Public Subnet: Named public sub  e.g,10.0.0.0/20
   
![wel](./img/pub-sub.png)

2. Private Subnet: Named private sub1 e.g,10.0.16.0/20
   
![wel](./img/priv-1.png)

2. Private Subnet: Named private sub2 e.g,10.0.32.0/20
   
![wel](./img/priv-2.png)

After adding all three subnets Click on create subnet

![wel](./img/sublast.png)

#### Step 4:Configure the Public Subnnet
 * Enable Auto-Assign Public IP for the public subnet to allow it to access the internet
  
  ![wel](./img/enbautoi-p.png)

#### Step 5: Attach an Inernet Gateway
 * Create an Internet Gateway(IGW) and attach it to your VPC.
 ![wel](./img/cr-igw.png)
 ![wel](./img/igw.png)
 ![wel](./img/igw-vpc.png)
 * Update the Main Route Table to route internet traffic (0.0.0.0/0) through the IGW.
 ![wel](./img/rt.png)
  
#### Step 6: Create NAT Gateway
* Launch a NAT Gateway in the public subnet to allow resources in private subnets to acces the internet
![wel](./img/nat.png)
  
Step 7: Configure Route Tables
 * Create a private route table for the two private subnets
![wel](./img/pr-rt.png)
![wel](./img/pr-rtt.png)
 * Associate the NAT Gateway with this route table to route outgoing traffic from the private subnets through the NAT Gateway
  
  ![wel](./img/sub-ass.png)
  ![wel](./img/nat.png)

  ## 2. Create Security Groups
  Step 8: Create a Security Group for RDS
* Allow inbound traffic for:
  * MYSQL (port 3306)
  * SSH (port 22)
  
#### Step 9: Create Security Groups for Instances

  ![wel](./img/sg.png)
* Proxy Server Security Group: Allow inbound traffic for:
    * HTTP (port 80) 
    * SSH (port 22)
* Application Server Security Group: Allow inbound traffic for:
    * Tomcat (port 8080) 
    * SSH (port 22)
* Database Server Security Group: Allow inbound traffic for:
    * MYSQL (port 3306)
    * SSH (port 22) 
  
  ![wel](./img/allow-sg.png)
## 3. Deploy AWS Resources

#### Step 10: Create an RDS Instance

* Launch an RDS (Relational Database Service) instance, attach the RDS
security group, and specify the database name, username, and password.
![wel](./img/rds-1.png)
![wel](./img/rds-2.png)
![wel](./img/rds-3.png)
![wel](./img/rds-4.png)
![wel](./img/rds-5.png)
![wel](./img/rds-6.png)

#### Step 11: Launch EC2 Instances
![wel](./img/3-tier-instance.png)
* Proxy Server (Public Subnet):
  * Assign it a public IP
  * Install and configure Nginx to route traffic to the application server.
* Application Server (Private Subnet 1):
  * Install Java and Tomcat
  * Deploy the web application (student.war).
* Database Server (Private Subnet 2) 
  * Install MariaDB and Configure the database. 
## 4. Configure Proxy Server

#### Step 12:Install Nginx
 * SSH into the Proxy Server and install Nginx

![wel](./img/ssh-proxy.png)
![wel](./img/ssh2-proxy.png)
* Updated hostname using hostnamectl 

![wel](./img/proxy-ssh.png)
* Install Nginx
  
      sudo yum update
  ![wel](./img/proxy-yum.png)
          
      sudo yum install nginx -y
  ![wel](./img/ins.proxy.png)
  ![wel](./img/proxy-str.png) 

* Edit the Nginx configuration file to route traffic to the application server:
   
    Add the following under the location/ block:
     
      vim /etc/nginx/nginx.conf

    ![wel](./img/ngx.conf.png)


      location /{
        proxy-pass http://<private-IP-of-Application-server>8080/student/;
      }
    ![wel](./img/location-block.png)

* Restart Nginx
   ![wel](./img/re-ngix.png)

## 5. Configure Application Server
#### Step 13: Install java and Tomcat

 Install Java
 1. SSH into the Application Server:
   * Example
  
    ssh -i your-key.pem ec2-user@<Application-Server-IP>
   * Use your terminal and connect to the applicatioon server via SSH and updated hostname using hostnamectl for understanding

  ![wel](./img/ssh-app.png)
  * Use the following command to install java
  
        sudo yum install java -y

    ![wel](./img/install-java.png)

* This installs the latest version of Java available in the repository. Java is required for running Tomcat as it is a Java-based application server.

Install Tomcat
1. Download Tomcat:
   
* Download the Tomcat binary distribution using the curl command:
![wel](./img/down.png)

      curl -O https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.98/bin/apache-tomcat-9.0.98.tar.gz
  ![wel](./img/tomcat-download.png)   

  
* Ensure the URL is correct and matches the desired Tomcat version.
2. Extract Tomcat:
   * Extract the .tar.gz file
    
         tar -xvf apache-tomcat-9.0.98.tar.gz
    ![wel](./img/tar.png)
   * By default, the extracted folder is named apache-tomcat-9.0.98 . Move this
folder to /usr/local or a directory of your choice for consistency:

         sudo mv apache-tomcat-9.0.98 /usr/local/tomcat
#### Step 14: Deploy the Application

Download student.war and MYSQL Connector
1. Download the application (student.war):
* The student.war file contains your application code in a deployable format
* Run
  
      curl -O  https://s3-us-west-2.amazonaws.com/studentapi-cit/student.war
![wel](./img/stud.war.png)

2. Download the MySQL Connector:
  
* The MySQL connector ( mysql-connector.jar )allows Java applications to
connect to MySQL databases.


![wel](./img/sql-conn.png)

3. Place the MySQL Connector in the lib Directory:
  * Copy the mysql-connector.jar file to the lib directory of Tomcat:
     
         sudo cp mysql-connector.jar /usr/local/tomcat/lib/
![wel](./img/lib.png)

4. Deploy the Application
  
* Place the student.war file in the webapps directory of Tomcat:
  
       sudo cp student.war /usr/local/tomcat/webapps/
![wel](./img/webapps.png)
#### Step 15: Configure Database Connection

1. Edit context.xml File:
  
* Open the context.xml file in a text editor:
  
      sudo vim /usr/local/tomcat/conf/context.xml

![wel](./img/conte.xml.png)
2.  Add Database Connection Details:
   
* Add the following inside the <context> tag:
  
![wel](./img/context.xml.png)

* Replace <RDS-Endpoint> with the actual endpoint of your RDS instance.
  
* Save and exit the file.
  
#### Step 16: Start Tomcat
1. Start Tomcat
  
  * Navigate to the bin directory of Tomcat:
  
        cd /usr/local/tomcat/bin

* Start Tomcat using:

       ./catalina.sh start
 ![wel](./img/catilina.start.png)      
* Tomcat will now deploy the student.war application. Check the logs to ensure
everything works:

      tail -f ../logs/catalina.out
#### Step 17: Install MariaDB
1. SSH into the Database Server:
  
   * Connect to your database server:

         ssh -i your-key.pem ec2-user@<Database-Server-IP>
    ![wel](./img/ssh-db.png)

2. Install MariaDB:
  
       sudo yum install mariadb105 -y
  ![wel](./img/mariadb.png)

  #### Step 18: Configure the Database

1. Connect to RDS:
* Use the MySQL client to connect to the RDS database:
  
      mysql -h <RDS-Endpoint> -u admin -p
![wel](./img/conn%20to%20rds.png)
* Enter the password when prompted.

2. Create the Database and Table:
* Run the following SQL Commands:
  
      CREATE DATABASE studentapp;
      USE studentapp;
      CREATE TABLE students (
      student_id INT NOT NULL AUTO_INCREMENT,
      student_name VARCHAR(100) NOT NULL,
      student_addr VARCHAR(100) NOT NULL,
      student_age VARCHAR(3) NOT NULL,
      student_qual VARCHAR(20) NOT NULL,
      student_percent VARCHAR(10) NOT NULL,
      student_year_passed VARCHAR(10) NOT NULL,
      PRIMARY KEY (student_id)
      );
  ![wel](./img/studentapp.png)
  ![wel](./img/stutable.png)
* This creates the database and table required for the application

#### Step 19: Test the Application
1. Access the Application:
  
* Open your browser and enter the public IP of the Proxy Server.
  ![wel](./img/output-proxy.png)
  ![wel](./img/stu-op.png)
* Nginx (configured as a reverse proxy) will route traffic to the application server.
  ![wel](./img/re-stu-op.png)
2. Verify:
* Check if the application loads correctly.
* Test database interactions by using the application's functionality.
![wel](./img/final-stuop.png)

## Summary:
This Three-Tier Application Project demonstrates how to design and deploy a secure and scalable architecture on AWS using separate Presentation, Application, and Data layers.
By creating a custom VPC, configuring public and private subnets, and using services like the Internet Gateway, NAT Gateway, and Route Tables, the environment ensures both security and controlled access.

The web server in the public subnet handles user requests, the application server processes business logic in a private subnet, and the database server securely stores data in another private subnet.
This layered approach improves security, manageability, and scalability, making it suitable for real-world cloud applications.
