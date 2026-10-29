Secret Word for this lecture is is
# What is Information Security?
Information security refers to the processes and methodologies that are designed to protect sensitive information or data from unauthorized access, use and misuse, disclosure, modification, destruction, or disruption.

* Covers the validity or genuineness of the information and rejection of false information received from others.
* The terms "information security," "computer security," "data security," and "information assurance" are frequently used interchangeably.
* Their common goal is to protect the Confidentiality, Integrity, and Availability (CIA) of data.

<img width="359" height="331" alt="image" src="https://github.com/user-attachments/assets/9aa685b7-1d55-4f76-b1ca-f3a603b6ad84" />

### Objective of InfoSec:
The objective of InfoSec is to protect:
* Information
* People
* Systems
* Hardware the store, transmit, and process data
* Resources

### Consequences of Inadequate InfoSec:
1. What happens if a system in breached?
2. What is just a password?
3. an entire corporate database?
  * What data populates it? Who/What has access? Is it encrypted?
4. An electrical facility?
  * How fast do I have to drive away?!

### Requirements:
* The requirements of information security have undergone major changes in the last few decades.
* It used to be more restricted to physical access: guarded rooms, locked security cabinets, etc.
* Now, automated tools became a necessity for protecting data as it is stored, transmitted, and processed.

# Layers of Security:
<img width="502" height="335" alt="image" src="https://github.com/user-attachments/assets/64e4e0ff-2901-45bf-9450-82efa198c53a" />

### Communications
Since TCP/IP connects all the things...

Network security became extremely essential to protect data that is being transmitted and guarantee that the data is not tampered with during the transmission.

### Physical
* Physical Security is still a significant part of any security system and cannot be ignored.
  * Insecure server rooms doors, keys, ID's, no timeout on system, network devices open in a classroom.
* Hardware Security can be primarily considered under Physical Security, even through some of the components of the hardware can considered under other securities such as Network Security.

### Software
* Deals with Operating System Security, Application Security, Software utilities/tools, including the very tools used to provide information security.
* More devices = More Software = More things that can/do go boom.
* In practice, secure design + development + deployment is lagging behind significantly.
<img width="325" height="314" alt="image" src="https://github.com/user-attachments/assets/e4737465-1741-4a19-8197-e3060470b7b3" />

### People
* Awareness of Risks
  * "But I always get .exe's as attachments"
* Motivation
  * "We have a good security team, so I click stuff"
* Training
  * "What's a malware?"

### Security Layers:
<img width="538" height="391" alt="image" src="https://github.com/user-attachments/assets/894e90d6-3cd4-46bf-89fe-b1d5bd242a70" />

### Comprehensive Security:
* An effective Information Security Architecture should consider all layers without omitting any of them.
* It should also consider the effectiveness and have an integrated view of all of them.
* This is Defense in Depth.
<img width="465" height="415" alt="image" src="https://github.com/user-attachments/assets/8d16ede9-c8f6-4ab4-90e6-c0767531b11f" />

### Information Security:
* Access/User: Authentication/Authorization, security clearance.
* Application: controls over web servers, databases, encryption, identity management.
* Network Security: IDS/IPS, anti-virus, Hardening of servers.
* Physical: locks, fire protection.

# Definitions:
### Terms:
* Authentication: The process that companies use to confirm that only the right people, services, and apps with the right permissions can get organizational resources.
* Authorization: The right or a permission that is granted to a system entity to access a system resource.
* IDS: An intrusion detection system (IDS) is a network security tool that monitors network traffic and devices for known malicious activity, suspicious activity, or security policy violations.
* IPS: An Intrusion Prevention System (IPS) identifies malicious traffic and blocks it from entering the organization's network.
* Hardening of Servers: The server hardening process reduces your business' attack surface and helps you guard against ransomware, malware, and other cyberthreats.
* Access control: A data security process that enables organizations to manage who is authorized to access corporate data and resources.

### Security Frameworks:
* ISO/IEC 27001:2013: Specifies a management system that is intended to bring information security under management control and gives specific requirements.
* NIST Special Publication 800-39: Managing Information Security Risk.
* NIST Special Publication 800-53 Revision 4: Security and Privacy controls for Federal Information Systems and Organizations.
* SABSA: "methodology for developing business-driven, risk and opportunity focused Security Architectures at both Enterprise and solutions level that traceable support business objectives."

### Policies, Procedures, and Processes
* Information Security Management Systems Policy
* Access Control Policy
* Information Classification and Handling Policy
* Physical and Environmental Security Policy
* Acceptable Use of Assets Policy
* Clear Desk and Clear Screen Policy
* Privacy and Protection of Personally Identifiable Information Policy
* Mobile Devices and Teleworking Policy
* Backup Policy
* Restrictions and Software Installations and Use Policy.

# Security Implementation Cycle
This is similar to other Design and Implementation Cycles: Software Development, Network Design, Architecture.
<img width="456" height="412" alt="image" src="https://github.com/user-attachments/assets/31455701-6fac-4b0a-a00f-265549952842" />

### Risk Assessment:
There are various risk management methodologies available for ensuring effective risk assessment.
* Risk Management - Principles and guidelines (ISO/IEC 31000:2009)
* Operationally Critical Threat, Asset, and Vulnerability Evaluation SM (OCTAVE)
* Risk assessment methodology specified by NIST (SP 30, 39 & 53)
* Risk IT framework by Information Systems Audit and Control Association (COBIT)

Regardless of the method, risk assessment as a process has to be carried out methodically and effectively to derive the required benefits.
* Risks in the context of the entire organization
* Vulnerabilities and Threats to information assets
* Current controls that are in place
* Quantification of the risk to understand risk exposure.
<img width="361" height="322" alt="image" src="https://github.com/user-attachments/assets/bcc79024-d7bc-485f-8270-3a3aee7804be" />

### Planning and Architecture:
* In an existing organization, planning may commence with the planning for effective risk assessment involving all the stakeholders as relevant.
* In a new organization, the planning may be carried out to effectively approach achievement of information security using relevant steps as suggested by appropriate frameworks or methodologies.

Plans:
* Identify the owners for various activities, roles, and responsibilities for the effective execution of these plans.
* Schedules used also clearly depicts the timelines, keeping in mind various dependencies and constraints.
* Integrated, methodical, and well-coordinated approach, leading to effective information security infrastructure or architecture rather than an ad-hoc approach that can create side effects or make the implantation ineffective.
* Effective information security infrastructure or architecture provides ease of use and generates confidence to all the stakeholders including business users.

### Mind The Gap Analysis:
* Reveals unknown vulnerabilities
* Ensures our protection systems continue to work after changes
* Periodical gap analysis to check on:
  * Implementation of policies, procedures, and processes
  * Effectiveness of existing protective mechanisms
* This may be done through periodical risk re-assessments leading to additional control to be implemented through new risk treatment plans.

### Implementation and Deployment:
Implementation done in silos rather than organization-wide does not provide adequate protection
* Efforts related to information security need to be thought of in an integrated manner by involving all the relevant stakeholders
* Implemented based on their dependencies
* What would the impact of requiring Champlain student users to change their password every month?
* What would be the impact of requiring Champlain staff users to change their password every month?
* Are the risks different for these situations?

### Operations:
* Operations (day-to-day activities) carried out according to established policies, procedures and processes.
* Violations to speed up the activities or ignorance can lead to serious consequences.

### Monitoring:
* Integral part of any activity whether it is business-related or information security-related.
  * Monitoring threats so we can react to them effectively and timely
  * Time-consuming to find all intruder activities manually through logs.
  * There are many tools available to monitor, filter detect, and/or alert:
    * Firewalls and IDS/IPS
    * Resource usage monitoring
* If not done on a timely basis, may lead to systems not being usable or available.
* Log Analysis carried out to understand causes better and may create newer defensive mechanisms.

### Legal Compliance and Audit:
One of the biggest threats to an organization's existence is non-compliance to legal requirements. Organizations can be permanently shut down if the non-compliance is severe.
* Laws enacted to prevent the misuse of IT and those need to be adhered to. May require special skills to understand the compliance in the context of information technology.
* Periodic audits by knowledgeable independent or internal experts

Compliance check on various policies, procedures, or processes
* Context changes, but these polices and processes are not modified.
* New employees join, but are not trained on policies and processes.
* Requisite focus on effective implementation of policies and processes gets low priority.
* Organizations should have strong periodic internal audits coupled with external audits by independent experts occasionally/
* Management should provide necessary focus on these so that even if the organization wades off a little, it is again brought back to the right path.

### Crisis Management:
* Crisis Management Plan, Business Continuity Plan, or Disaster Recovery Plan are interchangeably
* Organizations can face crisis because of natural disasters, mistakes of employees, senior management, or because of the external attacks like the attacks from hackers.
* Need to respond effectively and also restore their business back to normalcy after such attacks.
* Well-planned business continuity and crisis management plan should be put in place by every organization.
* Disaster recovery and business continuity should become and integral part of the planning process of every organization.