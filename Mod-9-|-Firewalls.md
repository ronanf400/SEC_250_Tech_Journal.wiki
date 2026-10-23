The Secret Word is or

# Recap - Network Security:
Some of the items affecting CIA in Network Security are:
* Network Access Attacks
* Dos/DDos Attacks
* Reconnaissance Attacks

* Closed Networks
  * Historically, networks were "closed". Access was limited to known machines.
  * <img width="755" height="278" alt="image" src="https://github.com/user-attachments/assets/a4caf404-91e2-4fd2-a805-7520cc339fce" />
* Open Networks
  * "Open Networks" allow for more flexible connections via the Internet.
  * <img width="602" height="321" alt="image" src="https://github.com/user-attachments/assets/71a691a1-76a5-4643-ae28-d6c450b215f5" />

Security Device Analogies:

<img width="821" height="375" alt="image" src="https://github.com/user-attachments/assets/6508b36b-ba7f-4c4e-ae41-7304fc2245b7" />

# 3 Basic FW Functions:
* Packet Filtering
  * The Firewall inspects every packet, then compares it to filtering rules.
  * Does not remember the network state, also known as stateless firewall.
* Stateful Packet Filtering
  * Tracks the network state for entries and exits.
* Application Level Gateways (Proxy)
  * Looks at packets for almost all transport layers, where the others look only at layers 2 and 3.

## Packet Filtering:
<img width="540" height="323" alt="image" src="https://github.com/user-attachments/assets/20f3eecd-00dd-4caa-bdb2-51fc1c8e7602" />

Packet Filters usually permit or deny network traffic based on:
* Source and destination IP addresses
* Protocol such as TCP, UDP, or ICMP
* Source and destination TCP or UDP port addresses
* IP fragmentation flag
* Direction of packet (inbound or outbound)
* Physical network interface

IPV4 headers contain:
* IP Source Address
* IP Destination Address
* IP Protocol

<img width="260" height="192" alt="image" src="https://github.com/user-attachments/assets/03ef159b-f268-47a9-ac8f-b099c794d823" />

TCP packet headers contain:
* Source Port
* Destination Port
* Flags Field

<img width="318" height="193" alt="image" src="https://github.com/user-attachments/assets/850a09be-df22-41cc-8c48-61f971acff75" />

### Packet Filtering with Firewall Rules:
Below is an example of a firewall with Packet Filtering set up to allow an external IP address and the Internal Network to allow all IP traffic.

<img width="661" height="224" alt="image" src="https://github.com/user-attachments/assets/642a43e6-d3bd-4533-8598-08fdd3fc7817" />

### Packet Filtering - Pros and Cons:
* Pros:
  * Simple rules to create individually (Allow or Deny)
  * Strategically placed Packet Filter Firewalls can protect and entire network
  * Packet Filtering is widely available as Access Control Lists (ACL)
* Cons:
  * Requires the right strategy to configure it right globally
  * Once configured, it's difficult to test all rules work correctly
  * Doesn't remember the network state of previous packets.
    * Vulnerable to spoofing attacks.

## App Level Gateways (App Proxy):
Inspects packets from Data Link to the App layer, then determines whether or not to let it through.

<img width="611" height="252" alt="image" src="https://github.com/user-attachments/assets/089f64b0-94c6-4821-b68c-77ff4c41d54c" />

* Pros:
  * Denies direct connections between internal and external.
  * User-level authentication.
  * Inspected up to Application Layer.
* Cons:
  * Take more CPU + RAM.
  * Slower
  * Doesn't support every application protocol.
  * New applications need new proxies.

# FW Deployment Architectures:
* Bastion Host:
  * Single Boundary.
  * FW between networks.
  * <img width="392" height="156" alt="image" src="https://github.com/user-attachments/assets/310b7a91-4815-4596-934c-bb633808f700" />
* Staging Area (DMZ):
  * Separates trusted network from Internet.
  * Filters DMZ traffic.
  * <img width="418" height="176" alt="image" src="https://github.com/user-attachments/assets/717a719f-88be-4b14-8924-d69499bf7532" />
* Multiple Firewalls:
  * Allows for further control and security.
  * <img width="417" height="264" alt="image" src="https://github.com/user-attachments/assets/cfea2948-ed9c-4bcd-abe8-df1a1c55e0b8" />

## Firewall Best Practices:
Block...
* Inbound traffic from non-authenticated systems
* Inbound ICMP
* Inbound SNMP
* In and outbound traffic from private addresses
* Traffic by default, then add services as needed
* Logging and Monitoring

Test rules multiple times!

# Intrusion Defense/Protection Systems (IDS/IPS):
Intrusion Detection & Prevention Systems complete Firewall setups by inspecting traffic.

IDS/IPS Terms:
* True Positives
* True Negatives
* False Positives
* False Negatives

## Types of IDS:
* Host Based:
  * Single System
  * Software-based
    * Single point of failure (SPOF) and takes up resources
  * <img width="578" height="249" alt="image" src="https://github.com/user-attachments/assets/5236a0e8-5cc5-4c7f-8016-24a0c66e5d6f" />
* Network Based:
  * Pros:
    * Same set-up as Host-based
    * Sensor devices alert for network attacks via central IDS device
  * Cons:
    * Far larger, greater visibility
    * Takes more network bandwidth
    * Longer time to get rid of False Positives

## Detection Methods:
* Signature Based:
  * Only detects known threats
  * Simplest detection method
* Anomaly Based:
  * Based on normal network behavior
  * Looks for things that break the pattern

### Qualities of effective Anomaly Based IDS:
Include a robust baseline profile for the entire network and segments.

Example profiles include:
* Web app remote logins by specific users
* Specific acceptable password design
* Traffic for peak and non-peak hours
* Connectivity patterns; mobile, external networks, etc.

### Types of Anomaly:
* Protocol Anomaly:
  * Looks for unusual, incorrect, or illegal requests and formats in protocols and RFCs. Examples include:
    * Corrupt Checksum.
    * Misuse of protocol and protocol service
    * Unusual TCP segmentation and flags
    * Protocol on non-standard port
* Statistical Anomaly:
  * Works from a baseline profile for network traffic.

## IDS Architecture:
<img width="726" height="375" alt="image" src="https://github.com/user-attachments/assets/e4b74a40-fc0b-4de4-a074-dbfb0459a29c" />

## Responses by IDS:
* Block/Deny the next packet
* Terminate network session via reset
* Drop packet from source
* Re-configure the Firewall

## Deploying IDS/IPS
* Detective/Passive/Span mode:
  * Watches via a switch SPAN port(s).
  * <img width="743" height="338" alt="image" src="https://github.com/user-attachments/assets/022d6346-835c-4d16-9f67-12f6d1a6e254" />
* Tap Mode:
  * Watches via Tap device.
  * <img width="733" height="364" alt="image" src="https://github.com/user-attachments/assets/5070f911-bcee-4d26-9d06-70c29176a40a" />
* In-line Mode:
  * Placed in front of network traffic and watches.
  * <img width="787" height="215" alt="image" src="https://github.com/user-attachments/assets/14f69f5a-61e2-4b91-a062-c359eccb312c" />