# secure-3-tier-student-app
Secure 3-Tier Student Management App on AWS-Java Tomcat+Nginx Reverse Proxy  + RDSMySQL . Implemented Secure SG rules: App SG allows only proxy SG(8080 , DB SG allows only APP SG (3306).)
# secure-3-tier-student-app

Secure 3-Tier Student Management App on AWS - Java Tomcat + Nginx Reverse Proxy + RDS MySQL

# Architecture
- **Proxy Tier:** 44.192.11.235 (student.proxy.server - i-0e584f201391eb708) - Nginx reverse proxy on port 80 -> 8080
- **App Tier:** 44.193.17.137 (student-app-server - i-0fd15774d6175c1a2) - Tomcat 9 + Java App
- **DB Tier:** RDS MySQL - students database

# Secure Security Group Implementation (Main Task)
- **App SG (sg-00d24dcb1b1bedd81):** Allows 8080 ONLY from Proxy SG (sg-03106a9aae84dbcfc) - Not 0.0.0.0/0
- **DB SG (sg-08acbcb802f1a360f):** Allows 3306 ONLY from App SG - Not 0.0.0.0/0
- **Proxy SG (sg-03106a9aae84dbcfc):** Allows 80 from 0.0.0.0/0

This is Zero-Trust 3-Tier Security - Public can't directly hit App or DB.

# Live Proof - Working via Proxy

Student Form accessible only via Proxy: http://44.192.11.235/student

![Form via Proxy](Screenshot%202026-12-05%20224055.png)
![DB Data](Screenshot%202026-12-05%20225335.png)
Direct App access http://44.193.17.137:8080/student times out - Proves SG security!

![Student Form](Screenshot%202026-12-05%20224055.png)

# Verification Steps
1. http://44.192.11.235/student -> Form shows (via Nginx)
2. http://44.193.17.137:8080/student -> Timeout (SG blocked - Secure!)
3. RDS: SELECT * FROM students -> Data saved

# Tech Stack
AWS EC2, Nginx, Tomcat 9, Java, RDS MySQL
