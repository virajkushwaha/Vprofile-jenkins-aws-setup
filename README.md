Vprofile-jenkins-aws-setup
The first thing you need to do is the setup instances on the awscloud.

Instances:

Nexus: You have to setup the instance with permission of the security group by click on network edit button on the right corner of the tab, then you have to define the security rule of it. And also give the permission of the securitygroup of jenkins on port number 8081 And the server is available on the 8081 port so do the neccessary changes

Jenkins: for setting up the jenkins you have to first enable the port 8080 from the security group of aws ec2 instances. Then login to the jenkins dashboard by typoing the cmd cat and the path of initialAdminPassword on the console of the jenkins. Now install the require plugins like: Nexus Artifacts Pipeline for maven integration Build Timestamp SonarQube Scanner Git Setting Up the Tools like JDK17 and MAVEN3.9 into the system also setting up the SonarQube on the jenkins by providing the secret key to it. In the security group of the jenkins you to add security group of the SonarQube on the port 80 SonarQube: For setting up the Sonar Qube you have to go through the security section Myaccount -> Security -> Genrate the secret key for User ans also set the expiration day as per your need

Use of the branch: main branch : it only have the read me file which have the instructions.
Jenkins-normal-setup: This branch have the basic project setup for the jenkins further more we have created the new branch and modify the jenkins file

Code-Analysis : this branch is for the code analysis through the jenkinfile and intergrating the sonarQube to check the code quality

Code-Analysis-Gate-Quality: this branch is for the checking how many bugs it contain if it contain more than 30 bugs than the build was fail..

NexusImplementation: this branch is setup by creating the repository and setting up the enviroment as per the code updated

The slack notification this provide the notification on the slack if anything goes wrong or if the build was successfull
