The secret word is brand

# Why do we need network security?
* Network security is everywhere, in every single industry.
* It's one of the most essential components of an organization's cybersecurity.
* At the most simple state, networking allows data transit between devices using binary states of electricty.

# Network Components:
Common Networking Components:
* Data: What is being sent
* Host/Receiver: Where the data is sent from/goes
* Medium: How the data is Transmitted: Wired/Wireless
* Protocol: A set of rules that standardize device communication

## Basic Networking Topologies:
* Bus: Uses a single cable that all data travels through.
* Ring: All network wraps around with a circular direction of traffic.
* Star: Uses a single network device to centralize network traffic.
* Mesh: A topology consisting of redundant connections
  * <img width="887" height="444" alt="image" src="https://github.com/user-attachments/assets/9b8cc0a3-aa50-4522-937b-dec449cfb6e3" />
* Hybrid: A combination of multiple topology types
  * <img width="789" height="445" alt="image" src="https://github.com/user-attachments/assets/9fac39c9-352e-4650-8f25-62d545d03a62" />

<img width="943" height="506" alt="image" src="https://github.com/user-attachments/assets/9e04ba48-5a98-48df-8ded-31596bde17c5" />

## Network Types:
* PAN: Personal Area Network
  * EX: Bluetooth connection
* LAN: Local Area Network
  * EX: PC1 to PC2
* WAN: Wide Area Network
  * EX: A connections of multiple LANS
* MAN: Metropolitan Area Network
  * EX: The entire city of Burlington

## Network OSI Model:
<img width="967" height="496" alt="image" src="https://github.com/user-attachments/assets/0e6fa907-b8a0-4078-a0c7-d510d1f4a535" />

# Network Security:
Common Terms:
* Vulnerability: Any weakness in the network and devices.
* Threat: What can go wrong because of the exploit of vulnerabilities or attacks on assets.
* Attack: Unauthorized action with intent to cause damage, hinder, or breach security.

## Network Vulnerbilities:
* Networking Devices
* Security Devices
* Protocols
* Weak Policies
* Improper Configuration

## Network Threats:
* Internal:
  * Out of date Security
  * Employees
* External:
  * Nation State
  * Cyber Criminals

# Protocols:
Each common protocol has a:
* Name
  * EX: HTTP, HTTPS, DNS, SSH, SMTP
* RFC #
  * EX: 2616, 2818, 1035, 4253, 5321
* Default Port #:
  * 80, 443, 53, 22, 25
* TCP (guaranteed delivery) or UDP (faster)
* Purpose

## TCP 3-Way Handshake:
The 3-way handshake establishes connections by:
1. PC-1: Sends a SYN request, asking for permission to connect.
2. PC-2: Responds with a SYN/ACK if open for connection.
3. PC-1: Sends ACK to then begin the connection.

# How Networks are Attacked:
Attackers need information about:
* Network layout: Topologies
* Hardware/Software
* Configuration settings
* Open ports + Services
* Vulnerabilities

It all starts with Reconnaissance!

## Denial of Service Attacks:
How can service be disrupted?
* Denial of Service Attacks:
  * Denial of Service Attacks make network/system resources unavailable by bringing down a network through a huge amount of network traffic.

### DDoS vs DoS:
* Denial of Service (DoS):
  * One source is used to take down or slow services.
  * EX: Sending an IP packet larger than the limit of 65536 bytes, causing system errors. (Who even still has a 16-bit integer limit today?)
* Distributed DoS (DDoS):
  * Multiple sources are used to take down or slow services.
  * EX: Botnet attack.

### Packet Floods:
DDoS, the 3-way Handshake, and the role of TTL:
* SYN Floods:
  * Attack sends a bunch of 'junk' SYNs, which consumes network/system resources & blocks others from communicating.
* TTL Floods:
  * Time to Live floods involve the attacker manipulating the IP header's TTL field which will aid in overwhelming the system. Attackers also may use shorter TTLs to force frequent routing updates.

## Smurf Attacks:
<img width="896" height="532" alt="image" src="https://github.com/user-attachments/assets/dd5c27df-158c-40ca-8995-b33aa4ba0670" />

## AITM:
Adversary-in-the-Middle (AITM/MITM)
* Adversary/Man in the middle attacks take advantage of weak encryption to insert themselves between a source and destination.
* This would intercept communications, allowing attackers to read, delete, or alter data before reaching its destination.

## Other Network Attacks:
* Sppofing:
  * A device on a network claims a fake source or destination address.
* Tunneling:
  * Bypassing network traffic control.
  * EX: SSH, VPNs, etc.
* Session Hijacking:
  * Attacker takes over a valid session between the user and the server.

# How to Protect a Network:
Implement Defense in Depth:
* Firewalls
* Network segmentation
* Subnets
* VLANS
* Session Management
* Admin accounts = admin work only
* Change all default configs
* Create and enforce clear and appropriate security policies:
  * Password requirements
* User/Employee training:
  * Avoid phishing emails