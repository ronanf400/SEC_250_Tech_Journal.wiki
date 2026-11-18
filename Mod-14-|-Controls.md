# NIST SP 800-53 rev.5:
We’re going to focus on [NIST Special Publication 800-32 rev.4](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf).
* While it does lean towards Federal environments, it provides solid guidance for industry, verticals, and orgs.
* For the majority of the CNCS program, it's about skilling up around most of the following controls in some form
  *  Building, Maintaining, Protecting & Defending Users, Systems, Networks, & Data.

<img width="512" height="203" alt="image" src="https://github.com/user-attachments/assets/b03d9bf2-ec8d-43b7-97cf-02d99f43b492" />

* There are 20 families / categories of controls, as shown above.
* Each Security Control family provides numerous controls:
  * EX: This is a subset of Access Control:
  * <img width="416" height="389" alt="image" src="https://github.com/user-attachments/assets/071e5333-72c1-4e1e-b773-a0a082ea3370" />

# NIST Families:

## Access Control (AC):
Manages:
* Account Management
* Separation of Duties
* System Use Notification
* Device Lock
* Session Termination
* Remote Access

## Awareness and Training (AT):
Manages:
* Literacy Training and Awareness
* Role-based Training
* Privileged-based Training
* Training Records
* Training Feedback

## Audit and Accountability (AU):
Manages:
* Event Logging
* Time Stamps
* Audit Review, Analysis, and Reporting
* Session Audit
* Monitoring for Information Disclosure

## Assessment, Authorization, and Monitoring (CA):
Manages:
* Connection Monitoring
  * Internal Traffic
  * External Traffic
* Penetration Testing
  * Testing organization security

## Configuration Management (CM):
Manages:
* Change Controls
  * Test, document, and approve before committing changes
* Authorization of Applied policies
  * What software can be installed
  * What software is pre-installed

## Contingency Planning (CP):
* Never abbreviate Contingency Planning.

<img width="1196" height="547" alt="image" src="https://github.com/user-attachments/assets/7cdf347d-b966-41c8-a33f-f823bf2db249" />

## Identification and Authentication (IA):
Manages:
* Managing Credentials
  * Password, Emails, IDs, etc.
* Authentication Policies
  * Multifactor, session timeouts, time-based access, etc.

## Incident Response (IR):
* Planning
  * Define roles, responsibilities, and guidelines.
* Training and Testing
  * Train and test employees on simulations for effectiveness.
* Monitoring and Handling
  * Document and handle incidents properly.
* Spillage
  * Spillage is the spread of an incident to other sectors, companies, clients, etc. When spillage occurs, action must be taken to inform affected and deal with the spread.

## Maintenance (MA):
All Maintenance need to be approved, monitored, and logged.
* System and Tools Checks:
  * Inspect all tools and software before use and application.
* Allow Remote Privileged Access:
  * In certain events, quick changes may need to be performed remotely, whilst ensuring a secure connection.

## Media Protection (MP):
Manages:
* Restrict access when required
* Label media properly
  * Confidential, Public, etc.
* Store and transmit data properly
  * Secure channels for media

## Physical and Environmental Protection (PE):
* Identification
* Physical surveillance
* Access records
* Emergency / backup power
* Fire detection and suppression
* Asset and information monitoring

## Planning Family (PL):
Manages
* Rules of Employee Behavior
  * NDA, social media, etc.
* System Security and Privacy
  * Plans + Architecture

## Program Management (PM):
Manages:
* Risk Management Strategy
* Privacy Reporting
* Data Governance and Integrity
* Threat Awareness Program

## Personnel Security (PS):
Manages:
* Personnel Screening
* Access Agreements
* Personnel Transfer
* Personnel Descriptions
* Personnel Termination

## Personally Identifiable Information Processing and Transparency (PT):
Manages:
* Authority to Process Personally Identifiable Information
  * Data tagging + automation
* Systems of Records and Privacy Notices
* Specific Categories of Personally Identifiable Information

## Risk Assessment (RA):
Manages:
* Dynamic threat awareness
* Predictive cyber attacks
* Vulnerability scanning
* Breadth and depth of coverage
* Risk response
* Criticality analysis
* Threat hunting

## System and Services Acquisition (SA):
Manages:
* Allocation of Resources
* System Development Life Cycle
* System Documentation
* Developer Security Privacy Architecture and Design

## System and Communications Protection (SC):
Manages:
* Denial-of-Service Protection
* Boundary Protection
* Transmission Confidentiality and Integrity
* Decoys

## System and Information Integrity (SI):
* System Monitoring
  * System-wide IDS
  * Wireless IDS
  * Indicators of compromise
* Software, Firmware, and Information Integrity
  * Centrally managed integrity tools
  * Firmware verification and protection

## Supply Chain Risk Management (SR)
Manages:
* Supply chain controls and processes
* Provenance
* Supplier assessments and reviews
* Tamper resistance and detection
* Component authenticity and disposal