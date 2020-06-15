I rent a Tencent Cloud server to store model files and data. This server is based on Linux 4.15 system(Ubuntu).  

## Server Information
IP address: 175.24.40.162  
User name: daben  
password: Wdb@970608  
CPU: 1 core  
RAM: 2G  


## How to log into Server
1. Windows  
>Using Putty or SSH client  
>Using Putty: user name:daben/root, host: 175.24.40.162, port: 22  
>Using SSH: type ` ssh daben@175.24.40.162`  
>Typing in password  


2. Linux/Mac OS X  
> Using terminal or cmd  
> type `ssh -q -l daben -p 22 175.24.40.162`  
> Typing in password  

3. GUI login  
> using TeamViwer  
> connect id `1560655507`  

## How to start Tomcat server  
SVM files and LDA files are stored at Tomcat server. So everyone can access from port 8081.  
> run `cd www/server/tomcat7/bin` to get into tomcat's bin folder  
> run `./startup.sh` to start Tomcat server 

## Where is the model file stored
All the SVM and LDA model files is stored in www/server/tomcat7/webapps/AutoCoach  
Everyone can access them using url: `http://175.24.40.162:8081/AutoCoach/ + filename`  
You can use FTP or ssh to upload files to server  
win: winSCP  
Mac: I don't know lol  


## How to use Cloud Database  
There is a MySQL 5.4.67 installed on server.   
`user name: root `   
`password: wdb97068  `  
Enter in MySQL: `mysql -uroot -p`  
Create databse  