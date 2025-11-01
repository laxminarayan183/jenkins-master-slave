## Apache tomcat installation

install java 
sudo apt install openjdk-17-jdk -y


1. go to apache tomcat website copy url of tar.gz file
2. wget paste here
3. unzip file using -zvxf file like - sudo tar -zvxf apache-tomcat-9.0.111.tar.gz
4. cd file
5. cd bin/startup.sh to check its working
6. remove valve in this folder context.xml
apache/webapps/manager/host-manager/META-INF/context.xml
apache/webapps/manager/manager/META-INF/context.xml

7. now add user in cd /conf/tomcat-users.xml
```
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<role rolename="manager-jmx"/>
<user username="tomcat" password="tomcat" roles="manager-gui"/>
<role rolename="admin-gui"/>
<user username="admin" password="admin123" roles="manager-gui,admin-gui,manager-script"/>
```

--------------------------------------------------------------------------

## Install jenkins

## 1. go to node create new node
- number of executors - 1
- remote root directory - /home/ubuntu
- labels - vinod
- usage -use this as much as possible
- launch method - launch via ssh
- Host - 2nd instance public ip
- credentials - add
     - select here - kind - ssh username with - private ip
     - id - 
     - username- ubuntu
     - private key - enter directly - here paste here .pem file you downloaded
     - then click add
- host key verification strategy - non verify verification
- availibility -keep this agent as much as posible
apply and save

## 2. now go to plugins install this - 
deploy to container , maven integration , pipeline stageview,Eclipse Temurin installer Plugin, git server,git push,git parameter, github integration,pipeline SCM API for Blue Ocean

## 3. now go to tools 
- jdk installation
add jdk  name - jdk17
install automatically
select here install from adoptium.net
version - jdk-17.0.11+9

- maven installation
name - maven
install automatically - install from apache
version - 3.9.7

then apply and save

## 4. add credentials for tomcat
- readentials -> global ->add credentials - select - here username and password
put here tomcat username and password like username - admin, password -admin ,id - admin

## 5. now create pipeline using maven
- name - 
- select this - Restrict where this project can be run
- label expression - agent name - agent1
- source management - git - repository url - 
- branch - */main 

- build -
- root POM - pom.xml
- goals and options - clean install package

- post steps 
- select here - invoke top level maven targets 
   - maven version - maven
   - goals - clean package

- Post build actions 
- select here - Deploy war/ear to a container
- WAR/EAR files - **/*.war

- Containers - select here - Tomcat 9.x Remote
- credentials - admin (you add this in credntials for tomcat)
- Tomcat URL - your tomcat url like - <Public_Ip_of_tomcat>

then apply and save


------or create pipeline syntax-------

```
pipeline {
agent  { label 'agent1' } 
tools{
    maven "maven"
    jdk 'jdk17'
}
stages {
    stage('Clone') {
        steps {
git branch: 'main', changelog: false, poll: false, url: 'https://github.com/hitu-1995/maven-web-app.git'
        }
    }
    stage('Build') {
        steps {
           sh 'mvn clean install'
        }
    }
    stage('Deploy to Tomcat'){
        steps{
            deploy adapters:[tomcat9(credentialsId:'tomcat-user',path:'',url:"<Public_Ip_of_tomcat>")],contextPath:null,war:'**/*.war'
        }
    }
}
}

```