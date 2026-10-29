Secret Word is Brand
# Securing Networks:
For the past few weeks, we've explored a variety of topics, from the attack types (web-based, backdoors, etc.) to some of the basic protection we can use (access controls, cryptography, and software security).
* The protections we've focused on so far are, mainly, endpoint specific.
* But how do we protect out data while it's moving?

There are 2 main ways for organizations to connect their networks with outside partners/vendors and internal, remote staff:
* Dedicated Leased Lines
* Shared network bandwidth (with existing lines)

## Dedicated Leased Lines:
* WAN Connections that are" Non-shared, and Physically private.
* Expensive
* Not always the best option for an organization.

## Shared Lines:
* Shared Lines are public WAN connections.

So how do we ensure our network traffic had Confidentiality (CIA) over publicly shared WAN connections?

# Virtual Private Networks:
Virtual Private Networks (VPNs) create a "virtual" tunnel connection routed through the Internet from a company's trusted network to the remote office/workstation.

## The CIA of VPNs:
* VPNs encrypt data before passing it through the tunnel to ensure Confidentiality of all data sent through.
* Data Integrity and Authenticity are also maintained before creation of the tunnel.
* VPNs don't impact Availability.

## VPN Advantages:
* Cost Savings
* Secure Remote Access
* Seamless Integration
* Extranet Connections
* Low Maintenance

<img width="458" height="301" alt="image" src="https://github.com/user-attachments/assets/6ab97fef-9efb-4bb2-82da-70481f5b283a" />

# Types of VPNs:
* Remote Access (host-to-site)
* Site-to-Site (Internet and Extranet)

## Remote Access VPN:
* Connection between the user and the LAN.
  * Host-to-Site
* Remote employees, once they connect to the Internet, use their VPN client to connect to corporate LAN.

<img width="424" height="282" alt="image" src="https://github.com/user-attachments/assets/885c1dab-bb29-4bbc-ac99-dabd95033666" />

## Site-to-Site VPN:
Connects one LAN to another LAN over Internet.
* Tunnel created between 2 VPN gateways.
* VPN gateways are responsible for authentication, network traffic, encryption, and integrity.
* Once a VPN gateway receives encrypted data, it:
  * strips headers,
  * decrypts content,
  * Relays unencrypted data toward the target host inside the trusted LAN.

<img width="377" height="253" alt="image" src="https://github.com/user-attachments/assets/f06a0f69-811a-42fc-be40-eacd4e485f3d" />

### Types of Site-to-Site VPNs:
* Internet Based:
  * Creates "single internal LAN" within an organization via different locations and LANs using VPNs.
* Extranet Based:
  * Multiple organizations create additional, but limited network access between themselves to share certian resources and access.

Most organizations use both methods.

<img width="655" height="388" alt="image" src="https://github.com/user-attachments/assets/b4c99239-911f-4bd9-b520-2a4ec1c1a023" />

# VPNs and Firewalls:
VPNs and Firewalls can be deployed separately, but combining VPNs and Firewalls ensure only authorized apps and users can access information.
* Traffic comes through the Firewall first.
* Only authentic traffic enters into the VPN tunnel.
* Proper policy and access control

<img width="449" height="226" alt="image" src="https://github.com/user-attachments/assets/fd9c1858-5fad-467f-b8a1-eb47e2a49541" />

# VPN Protocols:
VPNS support secured communication over public network(s):

Each party should know...
* How they securely communicate
* How they encrypt data
* How they exchange decryption keys

... so that each party can transmit information securely.

<img width="420" height="324" alt="image" src="https://github.com/user-attachments/assets/cdf0a894-9be2-43ec-86bd-24e0667103d8" />

VPN Connection has two phases:
1. Both parties establish a secure connection by identifying themselves as genuine parties & exchanging keys to support data encryption/decryption, and data integrity.
2. Data transfer happens with encrypted data, where only two parties know the keys.

<img width="378" height="300" alt="image" src="https://github.com/user-attachments/assets/6956456d-1f95-4ebb-92ea-b11778fd638d" />

For a secured connection, VPN protocols should support:
* Tunneling
* Data Authentication
* Data Integrity
* Data Encryption
* Anti-Replay Services

<img width="489" height="279" alt="image" src="https://github.com/user-attachments/assets/cd5218dc-2f14-426d-9e35-329b2ff6da70" />

* Tunneling:
  * Encapsulation of one type of data packest within another data packet.
  * <img width="414" height="231" alt="image" src="https://github.com/user-attachments/assets/21bbf426-624c-409c-a0da-a953d37376e6" />
* Data Authentication & Integrity:
  * Data authentication guarantees authenticity of two parties communicating with eachother.
* Anti-Replay Services:
  * Anti-Replay Services prevent adversaries from intercepting and changing packets. It's usually done by assigning a unique sequence number to each encrypted packet.
  * <img width="570" height="203" alt="image" src="https://github.com/user-attachments/assets/e4129056-5fcc-4089-8a10-9a5b1043e558" />
* Network Data Encyrption:
  * Implementation of VPNs are based upon one of the following products:
  * <img width="724" height="225" alt="image" src="https://github.com/user-attachments/assets/24a603fa-0614-4d2b-9fbd-626699041442" />

## Point-to-Point Protocol (PPP):
Full-duplex simulations and bi-directional operation: two directly connected network nodes can transmit and receive packets simultaneously.
* Delivered in order.
* Two separate channels.
* Common solution for easy connections.

Point-to-Point Tunneling Protocol (PPTP) allows PPP to be tunneled through IP networks. It provides congestion control and encryption for PPP packets.

<img width="361" height="319" alt="image" src="https://github.com/user-attachments/assets/6286c6c2-0cfc-4e62-bc40-1a29eb0d777d" />

* Initially designed for ISP to service dial-in lines.
* Needed to assign addresses and authenticate users.

How do we get PPP across various ISP networks using TCP/IP?

### Death of PPTP:
PPTP is considered an obsolete protocol due to unfixable vulnerabilities in its MS-CHAPv2 authentication and MPPE encryption, which can be cracked in hours.

## Layer Two Tunneling Protocol (L2TP):
Layer Two Tunneling Protocol is an extension of PPTP.
* L2TP connections are made up of two items:
  * Tunnel
  * Session
* While L2TP tunnels & connects, it does not authenticate nor encrypt data...

<img width="424" height="237" alt="image" src="https://github.com/user-attachments/assets/8b22a40c-ea64-4806-8ead-c55b4d5d1937" />

### Adding IPSec to L2TP:
L2TP is paired up with Internet Protocol Security (IPSec), which runs on Layer 3 of the OSI model.
* Main Functions: Authentication, Encryption, and Key Management.
* IPSec is a Protocol Suite, or multiple protocols packaged together.
<img width="383" height="218" alt="image" src="https://github.com/user-attachments/assets/37a6ad05-9062-4bfc-a84e-262df7ce7e66" />

## IPSec:
There are 2 main security protocols:
* Authentication Header (AH)
* Encapsulating Security Protocol (ESP)

There are 2 main modes:
* Tunnel Mode (site-to-site)
* Transport Mode (host-to-host)

### IPSec - Security Protocols:
There are 2 main security protocols:
* Authentication Header (AH)
* Encapsulating Security Payload (ESP)

Together, AH and ESP provide the full set of security features for IP, and these are configured in a data structure called Security Association (SA).
<img width="456" height="233" alt="image" src="https://github.com/user-attachments/assets/34d6a038-82e9-406b-bace-1886ca8fecd4" />

### IPSec - Security Architecture:
* Security Protocols:
  * Authentication Header (AH) and Encapsulating Security Payload (ESP)
* Security Associations:
  * What they are and how they work, how they are managed, and associated processing.
* Key Management:
  * Manual and automated via The Internet Key Exchange (IKE).

Cryptographic algorithms for authentication and encryption.

<img width="433" height="271" alt="image" src="https://github.com/user-attachments/assets/ec5bfb1f-bfe9-4b74-8de5-8e5f2b0a0659" />

### IPSec - Authentication Header (AH):
* Provides authentication of the origin and integrity of the datagram transported between two systems.
* Authentication Headers use a special hashtag algorithm and a unique key known only to the sender and receiver; this helps set up Security Association (SA).
* There are two modes of Authentication Headers:
  * Transport Mode
  * Tunnel Mode

<img width="889" height="378" alt="image" src="https://github.com/user-attachments/assets/f05eba56-2fc3-43ba-96dd-f26703935e7a" />

### IPSec - Encapsulation Security Protocol (ESP):
* Can be used alone or with AH.
* Encryption algorithms are specified by the SA during the negotiation phase.
* ESP is designed for use with symmetric encryption algorithms: DES, 3DES, RC5, RC4, & AES.
* ESP uses a shared key for encrypting and decrypting data, which is exchanged between the two parties/

<img width="511" height="166" alt="image" src="https://github.com/user-attachments/assets/9de770ce-af39-41e0-8b68-d6d27230e3c8" />

ESP has two modes:
* Transport Mode
* Tunnel Mode

<img width="486" height="244" alt="image" src="https://github.com/user-attachments/assets/8db66af9-c651-4d9f-a46c-3c1e821a43c9" />

### IPSec - Internet Key Exchange (IKE):
Before secure transmission can begin, both the sender and receiver need to negotiate on keys, which are defined in Security Association (SA).
* AH is used for authentication and integrity, ESP is used for privacy...
  * Both parties exchange "secret" keys
* Exchange of keys happens through protocol called Internet Key Exchange (IKE).

In summary, IKE uses Asymmetric Keys to establish a secure connection, which then exchanges a shares Symmetric Key for IPSec.

# Final:
* Most medium to large sized organizations have VPNs, so it's extremely useful to know about how they work.
* VPNS are useful for working remotely, traveling, or for privacy.
* VPNS can also be used inside another VPN to make the connection even more secure, but at the cost of network speed.