Secret word is admin
# Why Remote Access?
Although remote access may seem insecure, it is often necessary for quick response time.
* Two main protocols used for remote access:
  * SSH and RDP
* Authentiction:
  * Username, password, passphrase,

Remote access is only as insecure as you make it

## Telnet:
Telnet is a text based network protocol and application that connects a client and server between terminals.
* Does not include encryption
* Is the predecessor for SSH
* Requires Shell access
* Runs from CLI
* Connects by default to port 23

<img width="413" height="221" alt="image" src="https://github.com/user-attachments/assets/64bbb014-7927-450c-9c6d-135b0f47c961" />

# SSH vs RDP:
|  | SSH | RDP |
| - | --- | --- |
| Default Port | TCP 22 | TCP/UDP 3389 |
| Encryption | Asymmetric (key exchange) + Symmetric (session) | Symmetric (RC4) |
| Interface | Command Line | Graphical |
| Primary OS | Linux | Windows |
| Bandwidth | Low | High |
| Common Use | Server Admin | Desktop Support |
| Attack Surface | Brute force | Bluekeep, weak passwords |

## How SSH Works:
Shell Secure Protocol (SSH) runs on TCP/IP and utilizes asymmetric encryption to ensure the connection is secure.
* When network monitoring in Wireshark, the data remains encrypted due to being asymmetric. You need a private and public key, which Wireshark doesn't have.

<img width="468" height="227" alt="image" src="https://github.com/user-attachments/assets/0268ce26-0fca-4849-98dd-3f2d046a686b" />

## SSH Security Breakdown:
Common Attack Methods:
* Brute Force Attacks:
  * Use of automated tools such as Hydra to brute force an ssh connection.
* Credential stuffing:
  * Using leaked credentials to gain access.
* Default Credentials:
  * Not changing/modifying the default set-up credentials.
* Man-in-the-Middle:
  * An intercept of the SSH connection to capture session data or credentials.
  * <img width="388" height="232" alt="image" src="https://github.com/user-attachments/assets/7d4b8e9b-2c4b-44dd-b844-d9f8eb97777c" />
* Older SSH versions:
  * Out of date versions leaves vulnerabilities within the system.

Defense Measures:
* Use SSH Key Authentication
  * Asymmetric, Symmetric, Hashes
* Disabling root login
  * Precent direct access to root account and force elevation of privileges via sudo
* Changing default port from 22
  * Change to a higher non-standard port
* Implemtening fail2band
  * Python based intrusion prevention
* MFA and stronger passwords
  * extra layer of security for connections

## RDP Security Breakdown:
Historical Exploits and Vulnerbilities:
* DejaBlue:
  * A vulnerability found within certain Windows workstation/server versions
* Blue Keep:
  * Another vulnerability in older Windows versions enabling malware to spread without user action
* General Credential Theft
  * Access to a users RDP login allows for complete remote access to machines and resources

<img width="357" height="257" alt="image" src="https://github.com/user-attachments/assets/1c1ce8bc-b720-4175-9d34-c207512530a1" />

Defense Measures:
* Utilize RDP Gateway or VPN:
  * Hides the RDP port via a required VPN
  * <img width="343" height="401" alt="image" src="https://github.com/user-attachments/assets/4a6a6bd8-7852-427a-99b7-afd6571b8bc5" />
* Restrict by IP/Users Groups:
  * Create firewall rules only allowing RDP from specific IPs or defined Admin Groups
* Enable Network Level Authentication:
  * Requires users to authenticate before a live RDP session is created

### MFA and Zero Trust for RDP:
| MFA | Zero Trust |
| --- | ---------- |
| Adds extra layers of security onto login credentials | Verifies every device and user |
| Doesn't prevent lateral movement by threat actors | Prevents lateral movement by assuming all devices and users are threats, acts accordingly |
| Provides backup authentication | Enforces on-site security for remote connections |

## Remote Access Tools:
* PuTTY:
  * A GUI based SSH client
  * Used to remotely access and use workstations
  * Is free and works on Windows and Linux systems.
* Remote Desktop Connection:
  * Microsoft's remote access application.
  * Can be used to remotely access Windows and Linux machines.
  * Only runs on Windows.
* Remmina:
  * A Remote desktop client for Linux.
  * Used for remote access into Windows machines.
  * Offers lots of customization and flexibility, but is only for Linux.

# Network Traffic Analysis:
Important Of Network Analysis:
* Identify suspicious traffic patterns
* Recognize lateral attack movement
* Timeline incident activity
* Detect indicators of compromise (IOCs)

<img width="420" height="146" alt="image" src="https://github.com/user-attachments/assets/dbdb235b-4085-45e7-972b-90fdf4efbcdd" />

Wireshark Objectives:
* Identify ports 22 and 3389 in live traffoc
* Observe encrypted traffic and remote access paterns
* Understand protocol handshakes
* Practice display filters

## Wireshark Display Filters:

<img width="1048" height="505" alt="image" src="https://github.com/user-attachments/assets/b899bc98-215b-4935-854c-390c02a6cc28" />

## Log Analysis:
| Windows | Linux |
| ------- | ----- |
| Saved to Event Logs | Modern systems save to: `journalctl -u` |
| ID 1149 Connection Attempt | Older systems save to: `auth.log` |
| ID 4624: Successful Logon | |
| 1149 always procedes 4624 for RDP. Connections failed if 4624 doesn't follow 1149 | |

## Career Applications:
* SOC Analysts:
  * Monitor SIEM alerts and logs
  * Investigate suspicious access
  * Identify potential attacks live
* Digital Forensics:
  * Analyze network captures
  * Timeline connection
  * Extract Authentication logs
* Penetration Testers:
  * Test security configurations
  * Attempt credential attacks
  * Exploit misconfigurations
* System Administrator
  * Manage remote servers
  * Configure Services and accounts
  * Implement access controls

<img width="247" height="221" alt="image" src="https://github.com/user-attachments/assets/d34e952f-352b-449c-bda9-9b1f8da7aadc" />

<img width="1224" height="688" alt="image" src="https://github.com/user-attachments/assets/0634a14e-747e-491f-9ee0-eba777f4591b" />