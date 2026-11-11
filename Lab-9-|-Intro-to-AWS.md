# Deliverable 1:
### Step 1: Accessing the Learner Lab:
1. Login to your Kali VM. Go to your Champlain College email inbox. You should have received an email from AWS Academy in the last week.
2. Setup an AWS Learner Lab Canvas account using the link sent to your Champlain College email address.
3. Go to Modules - Learner Lab
4. Click “Start Lab”  and wait a few minutes as it loads.
5. The AWS Console icon above the terminal window will turn from yellow to green once the environment is running. Note: It commonly takes 3-5 minutes to load.
6. Click the AWS icon with the green dot to launch the AWS Console.
### Step 2: Launching an Amazon Linux Server:
1. Use the Services search bar and search for “EC2”.
2. Click EC2 to get to the EC2 Dashboard.
3. Click on the Instances “Instances” Menu on the left pane.
4. Click the orange “Launch Instances” on the right.
5. On the “Launch an Instance” screen:
  * Name your web server “your_name Web Server”
  * Select Quick Start Amazon Linux as the OS Image (default)
  * Select t2.micro as the Instance Type
  * Key Pair (Login) NOTE: This key is like a password - you will need access to it to log into your server.)
    * Choose “vockey”
  * Network Settings:
    * Create security group
    * Check allow SSH traffic from anywhere 0.0.0.0/0
    * Check Allow HTTPS traffic from Internet
    * Check Allow HTTP traffic from Internet
    * Leave defaults for “Configure Storage” and “Advanced Details”
  * You should be all set and can go ahead and click Launch Instance.
6. You should get a green screen showing the instance was launched. It will take a few minutes before it is accessible.
### Step 3: SSH into your Server:
1. Go back to the AWS Learner Lab Browser Tab and click “AWS Details”.
2. Click “Download PEM” to download the vockey key file (called labsuser.pem). Pay attention to where it is downloaded to.
3. On your Kali VM, open a terminal
  * Change your directory to the location where labsuser.pem is stored. Use the following commands:
    * cd <path to labsuser.pem>
    * ls -la labsuser.pem (to ensure the file is there)
  * Leave this window open and within the same directory.
  * In the AWS console, go to EC2 -> Instances -> Instances and click the checkbox next to the running instance.
  * In the lower pane, note the “Public IPv4 Address”.
    * NOTE: The “Open Address” link will not work- please don’t click that.
    * In the terminal, enter the following command:
      * sudo ssh -i labsuser.pem ec2-user@<your_public_IP>
        * Ec2-user is the default user for AWS Amazon Linux instances. 
        * Replace <your_instance_public_IP> with the address from section D of this step.
    * For any key usage prompts, answer “Yes”.
    * From here, you should have access.
### Step 4: Setup your Server as a Web Server:
1. Elevate your privileges so that you can install software:
  * sudo -i
2. Install Apache Web Service (aka httpd) with:
  * yum -y install httpd
3. Start the httpd service:
  * systemctl start httpd
  * Note: if you want to check the status of the Apache server (httpd), run the following command. It should show as Active.
  * systemctl status httpd
4. Change your directory to the web root directory using the following command:
  * cd /var/www/html
5. Use the nano command to create a default web page called “index.html” inside of this directory. 
  *nano index.html
6. From another device, open a new tab and enter in the Public IP of your AWS Server Instance.
7. You should see the message you wrote in the “index.html” file.

<img width="678" height="285" alt="image" src="https://github.com/user-attachments/assets/7c2063a0-f777-4a1a-9dd7-7fa5c3cba015" />

# Deliverables 2-3:
### Step 5: Enable HTTPS with a Self-Signed Certificate
1. Install the SSL module for Apache Yum -y install mod_ssl
2. Generate a self-signed certificate and private key.
  * openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/pki/tls/private/myserver.key  -out /etc/pki/tls/certs/myserver.crt
  * You will be prompted to fill in some fields. Enter whatever you'd like as long as it is easy to identify your submission from others. For Common Name, enter your server's Public IP address.
3. Edit the SSL configuration file
  * Nano /etc/httpd/conf.d/ssl.conf
  * Find the following two lines and update them to point to your new certificate and key:
    * SSLCertificateFile /etc/pki/tls/certs/myserver.crt
    * SSLCertificateKeyFile /etc/pki/tls/private/myserver.key
4. Restart Apache to apply the changes:
  * systemctl restart httpd
5. Test your HTTPS connection by navigating to your public IP address using https://<your_public_IP>

<img width="543" height="188" alt="image" src="https://github.com/user-attachments/assets/16b7f7b1-41f6-46fd-95ab-397b2b3b1378" />

<img width="544" height="344" alt="image" src="https://github.com/user-attachments/assets/76c958fe-8516-43c3-9bb8-e6caf1a64fbd" />

# Deliverables 4-6:
### Step 6: Installing a Web Application Firewall:
1. Install Modsecurity and the OWASP Core Rule Set
  * Yum -y install mod_security && yum -y install mod_security_crs
2. Verify the configuration
  * Grep -i “SecRuleEngine” /etc/httpd/conf.d/mod_security.conf
3. Confirm the OWASP CRS rules are loaded
  * Ls /etc/httpd/modsecurity.d/activated_rules/
4. Restart Apache to load the modules
  * Systemctl restart httpd
5. Simulate a SQL Injection Attack
  * From your host machine (not your VM), open a browser and navigate to the following URL:
    * https://<your_public_ip>/?id=1' OR '1'='1'

<img width="791" height="209" alt="image" src="https://github.com/user-attachments/assets/699378e7-3626-4dd8-af2d-6bf8590c5ffe" />

sure I guess it did work

6. Simulate a Cross-Site Scripting (XSS) Attack
  * From your host machine (not your VM), open a browser and navigate to the following URL:
    * https://<your_public_ip>/?search=<script>alert(‘xss’)</script>

<img width="792" height="330" alt="image" src="https://github.com/user-attachments/assets/96b255bd-8e6d-4391-ae05-65299b29c2d4" />

7. Simulate a Directory Traversal Attack
  * From your host machine (not your VM), open a browser and navigate to the following URL:
    * https://<your_public_ip>?file=../../etc/passwd

<img width="785" height="310" alt="image" src="https://github.com/user-attachments/assets/1ac985a5-1af1-41e5-ac55-87fb7c28b5ba" />

# Deliverables 7-11:
### Step 7: Analyze the Audit Log:
1. Back in your SSH session, read the httpd access log (run both commands):
  * Cat /var/log/httpd/access_log

<img width="1898" height="963" alt="image" src="https://github.com/user-attachments/assets/13dcccdf-295f-4529-8087-75cebe506be8" />

I believe that 930100 means path traversal, 941100 means XSS attack, and 942100 means SQL Injection.

2. Back in your SSH session, read the ModSecurity audit log:
  * Cat /var/log/httpd/modsec_audit.log
  * For each of our attempted attacks, look for the log showing that the activity was blocked.

<img width="1901" height="965" alt="image" src="https://github.com/user-attachments/assets/871d46ab-6e20-4f0f-b298-c30f18b8386d" />

<img width="1900" height="1005" alt="image" src="https://github.com/user-attachments/assets/3622731b-8467-4f6a-aad4-72bb5437adb7" />

<img width="1902" height="1005" alt="image" src="https://github.com/user-attachments/assets/567a72b7-8a71-4524-9cfe-69e47e85c208" />

<img width="758" height="274" alt="image" src="https://github.com/user-attachments/assets/6f872320-381f-49e5-b977-04fb735dfc0c" />

* A traditional firewall protects an entire network while a WAF only protects HTTP and HTTPS traffic. A traditional firewall operates at layers 3 and of the OSI model where a WAF operates at layer 7 of the OSI model.
* Signature Based Detection is weak towards new or modified attacks because it relies on matching signatures to known attacks. This would allow more creative attackers to bypass ModSecurity by finding a new route modifying a preexisting route to gain access.
* Despite being significantly more detailed, modsec_audit.log was significantly easier to read because the information was split into different sections, and all the important information was positioned towards the top of the file.