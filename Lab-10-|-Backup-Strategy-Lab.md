# Part 1: Operating system Backup Solutions
1. Windows Backup Options:
* Cloud-Based: 
  * Backups are stored offsite.
  * Main option on Windows
  * You need internet to access them.
* External/network drives:
  * Accessible without internet
  * You need to store the backups
* Legacy Backups:
  * Not supported any more
2. macOS Backup Options:
* Time Machine stores local backups which is similar to External/network drives on Windows. But Time Machine only works on external drives, while being the main option for backing up files on macOS.
* Time Machine needs double the storage as the device you are backing up, and only supports external drives that must be dedicated to exclusively Time Machine.
3. Linux Backup Options:
* Open Source backup tools have the advantage of you being able to modify them to suite your needs, so any feature you may want can be added by you.
* List of Linux Backup Tools
  * Duplicati: Backups personal files on local drives, ftp/sftp, and cloud services.
  * Timeshift: Backups snapshots of the file system incrementally.
  * Aptik: Backups a list of installed packages, fonts, desktop themes, icons, and entries in the file "/etc/fstab".
  * Rescuezilla: Backups a 1:1 copy of the hard drive's contents that can be used to USB or a network drive.

# Part 2: Mobile Device Backups:
1. iOS/iPadOS Backups:
* iCloud Backups backups backup anything not already able to be synced with iCloud, while computer backups can backup almost all device data, Both can't backup digital content, data already in iCloud, data in other cloud storage providers, Face/Touch ID, Apple Pay info, Apple Mail data, Activity, Health, and Keychain data (all three must be encrypted to be backed up), and offline maps.
* iCloud makes you pay a subscription to have enough storage for backups, while computer backups only requires available space.
* App data, photos, and messages must be backed up separately, either through iCloud or syncing with a computer.
2. Android Backups:
* Android has multiple backup solutions, while iOS only has two.
* Messaging apps and a small amount of others make you backup via themselves.
* Samsung has their own backup options, via their cloud storage provider.

# Part 3: Cloud Backup Services:
| Service | Storage Capacity | Cost | Features | Pros | Cons |
| ------- | ---------------- | ---- | -------- | ---- | ---- |
| Google Drive | 15GB-2TB | Free-$10/month | Integrated across Google Workspace, Useable anywhere with internet | Cheap, uses existing accounts | Locked to Google |
| iCloud | 5GB-12TB | Free-$70/month | Private Relay, Hide My Email, Homekit Secure Video | "Privacy" focus, Homekit integration | Can only be used on Apple Devices, Expensive on higher plans |

# Part 4: Local Backup Solutions:
1. External Hard Drives:
* To backup up my entire PC I would need 1TB or more of storage.
* A HDD is cheaper but slower and less reliable while a SSD is expensive but faster and more reliable.
* External drives should be replaced every 5 years.
2. Network Attached Storage (NAS)
* NAS is accessible from anywhere at anytime when on the network due to it being a server and can run servers for various pieces of software, two things eternal drives can't do.
* A pre-built NAS is more expensive than a DIY NAS, but you will spend more time setting up a DIY NAS than setting up a pre-built NAS.
* Depending on the variant of RAID being used, the entire system can fail if one drive fails, or the configuration can still persist if one or two drives fail.
* Either an external hard drive or NAS could work. I could fit all my data on an external hard drive, but a NAS would be nice to have for setting up game servers to play with friends on or running other software I don't want running on my main pc.

# Part 5: Account Security & Recovery:
1. Password Management:
* I currently use Google Password Manager because I am broke and I need something that can be accessed from multiple devices.
* Proton Pass fits my needs best as it's free, allows unlimited devices without paying, and I already have an account with Proton.
* Both allow backups and automatically sync to their cloud servers.
2. Multi Factor Authentication:
* My Champlain accounts, personal Google account, Roblox account, Steam account, Discord account, FAFSA account, and Microsoft account use MFA.
* I use an authenticator app for my Champlain Accounts and email is used by default for the others. I will never use SMS as SIM swapping has made it insecure, even for normal people.
* I don't have local backups of MFA codes as I didn't know you could do that.

# Part 6: Backup Strategy Fundamentals:
1. The 3-2-1 Backup Rule:
* 3-2-1 refers to 3 copies of data, on 2 different storage mediums, with 1 copy stored off-site.
* Each component of 3-2-1 is important as having 3 copies allows for redundancy, having 2 storage mediums allows the copies to be spread out, and having 1 copy off-site prevents data loss from occurring if the worksite is compromised.
* 3-2-1-1-0 is modern variant of 3-2-1 that refers to 3 copies of data, on 2 different storage mediums, with 1 copy off-site, 1 copy offline, and being sure that backups are verified to not have errors.
2. Data Classification:
| Data Category | Examples | Criticality | Current Backup Status |
| ---- -------- | -------- | ----------- | --------------------- |
| Personal Documents | Applications, resumes | High | Google Drive |
| Schoolwork | Essays, labs | Med | Google Drive |
| Photos | Cat photos | Med | Google Drive |
| Creative Projects | Images created in MS Paint, Davinci Resolve Files | Low | No Backup |
| System Configs | 3DS nand backup | Irreplaceable | Google Drive |

# Part 7: Your Comprehensive Backup Strategy:
1. Current State Assessment:
* I currently do not have a backup strategy due to not being able to afford the hardware needed.
2. Backup Strategy Design:
* Schedule:
  * Realtime Backups for System Configs.
  * Daily Backups for Personal Documents.
  * Weekly Backups for Schoolwork, Photos, and Creative Projects.
* Backup Locations:
  * Copy 1: Local Disk
  * Copy 2: NAS (external drive if costs are too high) via SFTP
  * Copy 3: Google Drive via File Upload
* Tools and Services:
  * Operating System Backup via External/Network Drives in Windows
  * Cloud Backup Service would be Google Drive
  * Local Backup Hardware would be an external drive, hopefully a NAS if afforable.
  * Mobile device backup via hybrid iCloud and Google Drive.
* Data Protection by Category
  * Personal Documents: Daily, NAS and Cloud, retained for as long as needed.
  * Schoolwork: Weekly, Cloud, retained for as long as needed
  * Photos: Weekly, NAS and Cloud, retained forever
  * Creative Projects: Weekly, NAS and Cloud, retained forever
  * System Files: Upon Creation, NAS and Cloud, retained forever
* Recovery Procedures:
  * I would recover from a failed hard drive by replacing the hard drive, using RAID 5 or 6, and restoring from Cloud.
  * I would recover from a ransomware attack by reinstalled the OS and restoring from Cloud or NAS.
  * I would recover from a lost device by restoring from Cloud or NAS and having a tracker on my device.
  * My estimated RTO would be 8 hours because I have the slowest and least consistent internet known to man.
* Testing and Maintenance Plan:
  * I would test restores every 3 months.
  * I would review and update my backup strategy when I test restores.
  * I would use checksums to verify the integrity of backups.

(unfortunately I can't afford this backup strategy because I am broke, but my 3DS nand backup is stored on Google Drive)