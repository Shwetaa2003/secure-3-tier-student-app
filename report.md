# Project 1: Java Application Deployment with Reverse Proxy on AWS

**Objective:** Deploy Java Student Registration App on AWS with RDS and Secure Reverse Proxy.

### 1. Infrastructure Setup
- **App EC2:** t3.medium - 44.193.17.137 - us-east-1 - Amazon Linux
- **Proxy EC2:** t3.small - 44.192.11.235 - us-east-1 - Nginx
- **RDS:** MySQL 8.0.33 - database-1 - studentdb

### 2. Application Deployment
- Used **Apache Tomcat 9** as Servlet Container
- Deployed `student.war` in `/var/lib/tomcat9/webapps/`
- Running internally on port 8080
- Verified: `curl localhost:8080/student`

### 3. Database Setup
- Created schema: `studentdb`
- Created table:
```sql
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100),
  course VARCHAR(50)
);
# Project Report - Secure 3-Tier Student App

Name: Shweta 
GitHub: https://github.com/Shwetaa2003/secure-3-tier-student-app
Live App:http://44.192.11.235/student

## 1. Objective
To make 3-tier app which is secure. where public could not access APP and DB directly , only should be with proxy

## 2. My Setup - Live Details
-Proxy Server (Public): 
  Instance i-0e584f201391eb708 / student.proxy.server / 44.192.11.235 
  here Nginx is there which sends 80 port to 8080.

-App Server (Private logic):
  Instance i-0fd15774d6175c1a2 / student-app-server / 44.193.17.137
 

- **DB:** RDS MySQL - database-1.cs70y064cdq0.us-east-1.rds.amazonaws.com
 3. Traffic Flow - Proxy -> Backend
User -> http://44.192.11.235/student (Proxy Nginx:80) -> http://44.193.17.137:8080/student (Tomcat) -> RDS MySQL (3306)
Direct hit to 44.193.17.137:8080 is blocked now.

## 4. Tools / Services Used
- AWS EC2 (2 instances), RDS MySQL, Security Groups
- Nginx Reverse Proxy, Tomcat 9, Java 11, MySQL client
- GitHub for report
- Commands used: sudo systemctl restart nginx, sudo nginx -t, mysql -h ... -u admin -p, history

## 5. Main Work - Secure SG Rules (This was toughest)

## first (Insecure):
App SG sg-00d24dcb1b1bedd81 opened through   8080 ko 0.0.0.0/0.anyone will open app directly.

## then (Secure):
- Proxy SG (sg-03106a9aae84dbcfc): 80 from 0.0.0.0/0 , 22 from My IP
- App SG (sg-00d24dcb1b1bedd81): 8080 ONLY from sg-03106a9aae84dbcfc (Proxy SG ID mistakely wrote ). 0.0.0.0 deleted this rule. Now direct on 44.193.17.137:8080 ip it shows timeout- it is the proof that data is  secure .
- DB SG (sg-08acbcb802f1a360f): 3306 ONLY from sg-00d24dcb1b1bedd81 (App SG). DB ka 0.0.0.0 bhi delete kiya.

## In Nginx config /etc/nginx/sites-available/student proxy_pass http://44.193.17.137:8080 .

## 6. Challenges I Faced & How I Solved
1.  502 Bad Gateway error: Nginx proxy_pass IP wrote wrong , i write it 44.193.17.137 private IP . then fixed with public ip. so it took 2 times to restrt nginx.
2.  Tomcat WAR was not deploying:no permission in /opt/tomcat/webapps,then i used sudo chown.
3.  RDS connect nahi ho raha tha:** DB SG me App SG allow karna bhul gayi thi, fir senior se pucha toh bataya source me SG ID dalna hai.
4.  Laptop hang: during ssh at one time 

## 7. Verification Proof
1. Via Proxy Working: http://44.192.11.235/student - Form is visible in - Screenshot 2026-12-05 224055.png
2. Direct App Blocked: http://44.193.17.137:8080/student - shows Timeout  - its the proof of secure data
3. DB Data: SELECT * FROM students; showing 3 data including shweta, vish, abhi - Screenshot 2026-12-05 225335.png
4. Terminal history: 04- terminal=history 132114.png includes all commands which i used.

## 8. My Learnings
It took time to learn SG. 

## 9. References
AWS Docs, Class notes, StackOverflow for Nginx 502 error.

## Conclusion
Project is working  via proxy and also secure. all proofs are in GitHub repo.
