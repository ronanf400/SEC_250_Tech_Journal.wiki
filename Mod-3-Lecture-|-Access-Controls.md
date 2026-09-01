Secret Word for this lecture is not

# How Does Access Control Work?
1. How do we control access to computers?
  * Who can log in? What can they do when they log in? What privileges do they have on individual systems?
2. How do we control access to data?
  * Data at rest, Data in transit, and Data being processed all need to be secured differently.
3. How do we control access to networks?
  * Who can connect to your network? What segments can they access? What resources are available to them?

### Access Control is Securing Against...
* Access to info by **un**authorized persons/programs/devices.
* Modification to info by **un**authorized persons/programs/devices.
* Destruction to info by **un**authorized persons/programs/devices.

This means any type of access to info needs to be protected.

### Access Control (AC) Implementation:
AC can be implemented in various ways:
* Locking your stuff.
* Logins and Passwords.
* Encryption.
* Digital Signitures.

Examples of AC:
* Entering into a data center using...
  * A physical key. an access code, biometric authentication.
* Prompt user with username and password for...
  * Accessing computing resources, accessing the network remotely.
* User denied access...
  * While attempting to access confidential files without proper permissions, while accessing personal details.

# CIA and Access Control:
<img width="355" height="251" alt="image" src="https://github.com/user-attachments/assets/2bc2f4c2-7149-4937-b6c6-e86e27f91ea3" />

### Who Can Access the Data?
Data is accessed by different types of users within the organization- the data owner, data administrator, data architect, and vendors.
* Data Owner: Owns the data.
* Data Administrator: Maintains the storage of data and who has access to data.
* Data Architect: Designs the methods in which the data is stored and accessed.
* Vendor(s): Sellers of data.

### How Does This Work with CIA?
* Confidentiality:
  * Making sure only those who are intended to see that data, can.
* Integrity:
  * For data administrators,, this means ensuring that the data being entered is accurate and consistent.
  * For a vendor, this means accuracy and consistency of the stored data.

### (Some) methods for Protecting Data Integrity:
* Checksums or hashes are the results of a hashing algorithm being used.
  * If a hash of a file being transmitted is the same on origin and destination, then the file hasn't been modified in transit.
  * Hashes like MD5 and SHA1 are often available to users to check that a download was successful.
* You can also set alerts on files using monitoring software.
* Encryption can be used to prevent people from accessing files, and therefore modifying them.

# Different items to AC:
There are three main components to Access Control:
* Network Access:
  * Must be restricted, protected, and monitored.
* System Access:
  * Servers, printers, or any other shared device on the network.
* Data Access:
  * Accessing and modifying files, documents, and databases.
  * Data should be restricted, protected, and monitored.

<img width="849" height="387" alt="image" src="https://github.com/user-attachments/assets/6f252371-7bba-4607-b7a9-3299cbe4494c" />

### Administrative Access Control
* Main driver for AC in organization.
* Ensured through policies and procedures.
* Requires appropriate and accurate description of roles and responsibilities.
* Separation of duties is necessary.
* Various AC strategies support this.

### Access Rights:
* Certain information must be read-only, so it can be seen but not changed.
* Some people may need the ability to change or modify content.
* Others may need to create new files or delete current ones.
* Individual and group policies can be used.

### Technical Controls:
* Passwords
* Smart Cards
* Encyrption
* Network Access
  * Routers, Switches, and Cables
* System Access

### Physical Controls:
* Network Segregation
* Perimeter Security
  * Security Guards
  * Badges, IDs
  * Biometrics
### Access Control Strategies:
* DAC - Discretionary Access Control
  * The data owner controls access.
* MAC - Mandatory Access Control
  * Access based on security clearance.
* RBAC - Role Base Access Control
  * Access based on job role.
* ABAC - Attribute Based Access Control
  * Access based on attributes and context.

# Implementation:
Some Examples...
* Access Control List (ACL)
  * Determines which users and processes are allowed access.
* File System Permissions operate as an ACL.
  * Read, Write, Modify/eXecute

### Network ACL:
* Acts as a network filter to filter out undesired traffic.
* Normally configured n routers or switched.
* Not as sophisticated as a firewall or other network security devices.
* When network packets arrives, router checks the ACL.
* As simple as permitting or denying hosts inside the organization network.
* ACL is implemented at the network layer of the TCP/IP.

### AAA:
* Framework for controlling access to computer resources, enforcing policies, auditing usage, and providing the information necessary to bill for services.
* Authentication: Process of verifying users by their profile.
  * Names, Passwords, Phones Numbers, Digital Signatures and Certificates.
* Authorization: Process of enforcing polices and access.
  * Time Restrictions, Resource Access, Restrictions, Multiple or Single Access.
* Accounting: Measures resources users consume.
  * Amount of system time, Amount of data sent/received, Logged usage info, Uses protocols like RADIUS, TACACAS+, and Kerberos.

### Identity And Access Management:
IDAM is a framework containing processes, technologies, and polices for managing digital identities and providing authentication and authorization controls ensuring data integrity.
* Enabling single ID across organizations and networks.
* Helps protect resources from unauthorized access and comply with security regulations.
* Comprised of People, Processes, and Tech to manage user ID and access.
* Provides correct info to the right user at the right time.

<img width="465" height="368" alt="image" src="https://github.com/user-attachments/assets/9e4efb55-36e4-457b-a7ed-a02761945098" />