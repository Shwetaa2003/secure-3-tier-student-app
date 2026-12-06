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
