The secret word is accounts.

# Data Backups:
Backups are the first line of defense for crashed systems, lost data, e-discovery, and recovery efforts after breaches and malware attacks.

## Types of Backups:
* Category 1:
  * Online Backups
  * Near-Line Backups
  * Offline Backups
  * Defined by time delay between current and saved data.
* Category 2:
  * Full Backups
  * Incremental Backups
  * Differential Backups
  * Defined by what data is saved.
    * <img width="722" height="406" alt="image" src="https://github.com/user-attachments/assets/ea61abb7-d1ce-4c00-be8b-859dd5292dd9" />
* Category 3:
  * On-site storage
  * Off-site storage
  * Defined by the location of where these backups are stored.
* Category 4:
  * Highly Automated
  * Scheduled and Automated
  * Manual Backups
  * Defined by the extent of automation of the backups.

## Importance of Backups:
Backups ensure a copy of data is always ready and accessible. With Ransomware attacks on the rise, backups become more important.
  * Offline backups can ensure that online attacks targeting data have no loss.
  * Off-site backups can ensure that data still exists if an incident involving physical security occurs.

## Backups Testing:
* Ensures Data Integrity
* Assesses Disaster Readiness
* Identifies any issues within the system:
  * Bottlenecks
  * With the data
  * With the hardware
* Ensures Compliance Standards

## RAID Backups:
RAID: Redundant Array of Inexpensive Disks
* Pros:
  * Provides Redundancy against hardware failure.
* Cons:
  * No protection from:
    * Ransomware
    * Accidental Deletion
    * Corruption

<img width="692" height="287" alt="image" src="https://github.com/user-attachments/assets/50c3c13d-70d7-4e7f-b3d2-c907a3da0913" />

## Popular Tolerance Mechanisms:
* Electronic Vaulting
* Remote Journaling
* Server Mirroring
* Server Clustering
 * <img width="554" height="372" alt="image" src="https://github.com/user-attachments/assets/96e3093c-c680-4816-b419-310bcf1b3607" />

## Cloud Infrastructure Backups:
A cloud infrastructure provides a low-cost, easy to use backup option for any organization size.
* The price continues to be competitive as more vendors enter the market.
* Can offer backup, replication, and recovery options.

# Backup Strategy:
Strategies based on:
* Systems in use
* Criticality to business
* Criticality to system function
* Criticality for data stored
* Tolerance for data loss

Some organizations have no tolerance for data loss, such as banks, reservation booking, and city governments.

<img width="496" height="469" alt="image" src="https://github.com/user-attachments/assets/f2ad1ee7-c530-41d9-a82d-7829408e324d" />

## 3-2-1 BackUP:
* 3: Three Copies of the Data
  * Including original data
* 2: On 2 Different Storage Medias
  * In case one media is lost, the other will be unaffected
* 1: One Copy Stored Off-Site
  * One copy should be stored off-site, in the case that a physical breach or incident occurs on-site

## Restoration Strategy:
Restoring from backups may not be the most effective if there's underlying issues with the backup devices
* Or there may not be enough time to complete the backup.
* Restoration strategies ensure backups are performing properly and under the requirements.

<img width="448" height="341" alt="image" src="https://github.com/user-attachments/assets/0d6313f3-22c8-460a-806d-9700fdcb084f" />

### RPO and RTO:
* RPO:
  * Recovery Point Objective
  * Maximum acceptable data a business can tolerate losing
  * EX: RPO of 15 minutes means a company can lose 15 min of data transactions without major consequences
* RTO:
  * Recovery Time Objective
  * Maximum time core applications can be down without consequences
  * RTO should be low
  * EX: RTO of 1 min means a company has 1 min to get the system online before there are major effects on running their servers.

## Concerns and Best Practices:
* Security Concerns:
  * Encrypted Backups
  * Verifying backups integrity
  * Protecting from physical threats
  * Understanding media shelf life
  * Missing a backup
* Best Practices:
  * Inventory backup media
  * Compliance + Auditing
  * Well thought out policy documentation
  * Having set time frames for backups and restoration as they can take a while to complete

# Cloud Computing:
Provisioned to use applications, platforms, and infrastructure from a third party, and not your hardware
  * Pay-as-you-go
  * Usually cheaper than setting up your own infrastructure
  * Great for test or dev environments
  * Great access, from smartphones to actual hosts

Cloud Service Models:
* Software as a Service (SaaS)
* Platform as a Service (PasS)
* Infrastructure as a Service (IaaS)

Deployment Models:
* Private Cloud
* Public Cloud
* Community Cloud
* Hybrid Cloud

<img width="883" height="468" alt="image" src="https://github.com/user-attachments/assets/bf3eb5fb-baa3-418d-b224-4b2a2ea96ab8" />

## Software as a Service (SaaS):
* Service whereby a software vendor is able to offer their software solution to the masses
* Some examples of popular SaaS solutions are Salesforce, Zoho Office, justcloud, and Dropbox
* Often a less expensive solution to servers and infrastucture

## Platform as a Service (PasS):
* Allows organizations to rent, design, dev, and test platforms/software
* Usually at a greatly reduced cost
* Usually pay-as-you-go
* Most popular example: Google Suite

## Infrastructure as a Service (IaaS):
* IT infrastructure required by nearly all orgs
* IaaS transitions data center costs to a more affordable budget
* Network is limited within an IasS
* Examples: AWS, RackSpace, BlueVM, Digital Ocean, Ravello

## Cloud Options:
* Private Clouds:
  * Has unique high security needs
  * Comes at a high cost with hardware, network, and infrastructure
  * More infrastructure needed for high availability
* Public Clouds:
  * Available to everyone
  * Cheapest Option
  * Good choice for startups
  * Difficult to monitor because of high volume of consumers
  * Harder to secure
* Community Clouds:
  * Belongs to a specific community (EX: Healthcare, Government, Social Services)
  * Managed by multiple orgs
  * Can be difficult to ensure proper info security
  * Spreads cross around the entire community (costs?)
* Hybrid Clouds:
  * A mix of any of the previously mentioned cloud options
## Cloud Security:
Cloud apps/data require lots of trust, privacy, and Service Level Agreements (SLAs)
* Patching & Hardening
* Encryption
* Logging & Auditing
* Access Controls
* Internet facing apps

<img width="447" height="397" alt="image" src="https://github.com/user-attachments/assets/78151864-8a57-4da3-b270-9161a3d3c852" />