Secret Word for this lecture is (lost media)
# Software Security: Overview
### Why do we need software security?
* Increased use of software and web-base applications and Internet of Things (IoT) devices gaining popularity. Most are not using the best/updated practices.
* Imagine what could go wrong for software programs that use or access information relating to areas such as Aviation or in the Medical field.

### Countermeasures:
* Completeness of Inputs: Ensures nothing important is missing.
* Correctness of Inputs: Ensures present data is valid and safe.
* Completeness in Processing: Ensures the system performed all the steps.
* Correctness in Processing: Ensures the system performed steps correctly.
* Correctness of Updates: Ensures updates(s) applied the correct values.
* Completeness of Updates: Ensures all updates occurred everywhere they should.
* Data in Transmission: Ensures data wasn't lost or altered.
* Data in Storage: Ensures that data remains accurate, unaltered, and consistent overtime.
<img width="611" height="564" alt="image" src="https://github.com/user-attachments/assets/68d58d58-9a71-45a1-8fa6-856ee023bac6" />

# Web Browsers, Servers, and Apps:
<img width="700" height="567" alt="image" src="https://github.com/user-attachments/assets/c2997d65-36c1-43f4-9f28-daaedb440d42" />

### Vulnerabilities in Web Applications:
* Misconfiguration
* Invalid Input(s)
* Not Patching Known Vulnerabilities
* Permissions
* Downloads
* Login/Logout Issues

### Vulnerabilities in Web Browsers:
* Bad Configuration
* Unnecessary and/or Not Trusted Add-Ons
  * Extensions; Puzzle Piece Icon on Browser
* Pop-Ups
  * Ads or icons that cover the screen, preventing the user from using the web page until they interact with it.
* Scripts
* Malware/Executables can be Run

### Vulnerabilities in Web Servers:
* Default Users/Permissions not Changed
* Sample Files/Scripts not deleted
* Default Configurations not Changed
* Directory Permissions
  * Defaults and Bad Set-Ups
* No Patches
* No Firewall Configuraion

# Common Attacks on Web Browsers/Servers:
<img width="623" height="568" alt="image" src="https://github.com/user-attachments/assets/c8a46ab8-0a95-404d-a3a6-673bde97be0a" />

### SQL Injection Attacks:
SQL = Structed Query Language, a very common language for databases.

Examples of SQL:
* SELECT ROLE from USERS where login='jones' and password='123456'
* UPDATE USERS SET phone="1-234-567-8910' where name='smith'
* DELETE from USERS where name='smith'

Used to:
* Understand database structures and contents
* Getting data from database
* Adding/Modifying/Dropping Data
* Bypassing Authentication
* Executing Commands Remotely

SQL Injection and Web Apps:
* Most web Apps have a form for data entry and are associated with a database.
* SQL injection can be used to retrieve information from a database or update a customer record.

### Command Injection Attacks:
Command Injection Attacks: An unsensitized input field allows for user data to enter into the system shell along with a legitimate prompt.

* `Ping 168.12.0.28 && dir` Lists all directory contents
* `Ping 168.12.0.28; cat /etc/passwd` Lists the contents of the passwd file (system account info)

### Buffer Overflow:
* Computer Programs take inputs & does computations on them. Modern programs call functions to perform common tasks.
* Inputs, such as a return address for a function call are stored in a stack.
* Buffer Overflow attacks occur when an application writes more data to a memory locations than what it can hold, overlapping data into the next adjacent memory space.
<img width="597" height="566" alt="image" src="https://github.com/user-attachments/assets/35fe4b27-71c7-46f6-a717-8a5feef8d8c8" />

### Cross Site Scripting (XSS):
* When inputs aren't validated, attackers can embed a script into an input field.
* It can be stored by the server and then passed to another user that then has it execute in their browser.
<img width="617" height="362" alt="image" src="https://github.com/user-attachments/assets/14c795ad-ed95-40d3-a042-f56a9bd0aeb9" />

* JavaScript was one of the first languages providing interactive web functionality.
* Security was not a major concern at the time of implementation.

XSS Injections can perform many actions:
* `<script>alert('hi')</script>` is a basic JavaScript popup alert.
* What happens when someone does this to a web form?

### Cookies:
What are cookies?
* Cookies are small files stored to maintain your data.
  * Settings/Preferences
  * Session Utilization
  * Authentications

Web applications would be more secure without JavaScript and cookies; but would people want that?

<img width="370" height="525" alt="image" src="https://github.com/user-attachments/assets/dca5f064-6c91-4bd3-98cb-40e79ce083d9" />

### Prevention:
* Validate all inputs:
  * Memory bounds, acceptable values, etc.
* Configure Web Applications appropriately
* Patch EVERYTHING!
  * Web Server, App Server, Database Server, Browsers, etc.
* Don't save your credentials in a web browser.
* Log off once done with a Web Application.

### Authentication + Encryption:
* To further protect data, we can take steps to ensure the site we connect to is legitimated and data is not readable by people who shouldn't be able to see it.
* How do we achieve this? Digital Certificates and TLS (https).