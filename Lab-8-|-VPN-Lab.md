# Deliverable 1:
### Part 1: OpenVPN Installation and Initial Setup:
* Both Students complete this part and Part 2 in their own VM. One student will be the server and the other will be the client, but you should run through the steps together since you will need both configurations and setups in your tech journal.

1. Install [OpenVPN](https://swupdate.openvpn.org/community/releases/openvpn-install-2.4.10-I601-Win10.exe) v 2.4.10 (Right click on the installer and run as administrator)
2. Accept defaults until the Choose Components screen. Make sure the following are checked:
  * OpenVPN Service
  * TAP Virtual Ethernet Adapter
  * OpenVPN GUI
3. Complete the installation. When prompted to install the TAP-Windows driver, click Install.
4. We are going to rename the TAP adapter to prevent confusion later: 
  * Open Network Connections: press Win + R OR search for run. Use run to open ncpa.cpl
  * Find the new TAP-Windows Adapter that was just installed
  * Right-Click the adapter and select “Rename”
  * Name your adapter following this convention:
    * Server: Firstname-VPN_Server
    * Client: Firstname-VPN_Client
5. Take note of your IP address for later:
  * My ip: 10.0.17.22
  * Partner ip: 10.0.17.23

<img width="603" height="277" alt="image" src="https://github.com/user-attachments/assets/a70b87c4-5d2b-45ae-9ba3-efa64dfb7e73" />

# Deliverable 2:
### Part 2: Key Generation and Distribution:
1. Server: Open a command prompt as an administrator
  * Navigate to the OpenVPN Folder: `cd “C:\Program Files\OpenVPN\bin”`
  * Generate the Static Key: `openvpn --genkey --secret “C:\Program Files\OpenVPN\config\key.txt”`
  * Figure out a way to send your key to the client machine, using any available SECURE method.
    * It’s super important that it is secure. Think about it- if you share your symmetric key over an insecure channel and it is intercepted, your VPN tunnel is compromised and essentially useless (HINT: SCP or some other secure file transfer protocol. When installing SSH make sure to start it via powershell).

<img width="872" height="530" alt="image" src="https://github.com/user-attachments/assets/e6cc60e0-2177-48f2-855a-d1f6d8df709f" />

<img width="827" height="491" alt="image" src="https://github.com/user-attachments/assets/42ef9cac-3937-4888-9423-5e4f5ed3b9e8" />

# Deliverable 3-5:
### Part 3: Configuration and Tunnel Setup:
1. We will be using the private IP space of 10.0.0.0/8 for our VPN tunnel. Coordinate with your partner to pick a random value for X between 0 and 255 to use as a subnet for your connection. (25)
2. Server: Create a configuration file for the server in C:\Program Files\OpenVPN\config\server.ovpn that looks like this:

`dev tun`
`remote (ENTER CLIENT IP)`
`ifconfig 10.1.X.1 10.1.X.2`
`secret C:\\Program\ Files\\OpenVPN\\config\\key.txt`
`--float`
`# This is my VPN Server Config! -<Server Student's Name>`

3. Client: Get the LAN IP of the server (needed for the remote address) and create the following configuration file in C:\Program Files\OpenVPN\config\client.ovpn:

`dev tun`
`remote (ENTER SERVER IP)`
`ifconfig 10.1.X.2 10.1.X.1`
`secret C:\\Program\ Files\\OpenVPN\\config\\key.txt`
`--float`
`# This is my VPN Client Config! -<Client Student's Name>`

<img width="568" height="287" alt="image" src="https://github.com/user-attachments/assets/93eb762a-5c8e-4ca3-85ba-ee5c3c5864be" />
<img width="512" height="193" alt="image" src="https://github.com/user-attachments/assets/13ad921f-7389-40da-a9d7-ae104aafbef0" />

4. Server: The server must start the VPN tunnel first and then the client will connect to it. 
  * Right-click on the OpenVPN icon in the Notification Area, select “connect”
  * If there is no OpenVPN icon, run OpenVPN GUI from the OpenVPN Menu.
5. Client: Right-Click the OpenVPN GUI icon in the Notification Area, select “connect”
6. Both systems should show a green icon and display the tunnel IP in the connection notification.
7. Open the command prompt window. Run ipconfig  and find the interface for your new VPN IP address.


8. Ping each other’s VPN IP address (10.X.X.X) to verify connectivity via the tunnel.


# Deliverable 6:
### Part 4: VPN Log Analysis:
1. Right-click on the OpenVPN GUI icon and select View Log. This should open a text file. You can also open the log file directly from C:\Program Files\OpenVPN\log\
2. You can also check the Windows Event Viewer: Press Win + R, type eventvwr.msc, navigate to Windows Logs, then Application and filter by source “Open VPN”

* VPN Tunnel UP
  *<img width="811" height="397" alt="image" src="https://github.com/user-attachments/assets/164a92ca-5987-4b05-87d1-3f8d6d88e06a" />
* Incorrect key:
  * <img width="819" height="327" alt="image" src="https://github.com/user-attachments/assets/f7def618-4073-4de2-94d0-28ffd208e925" />


# Deliverables 7-8:
### Part 5: Other Windows Artifacts:
* If you disconnected the VPNs in the last deliverable, reconnect and make sure the right key is back in the config file.

https://docs.google.com/document/d/1ORiaEMzKH_5syjoR6u4w93N0-3YeAexzplMzN46vTwI/edit?tab=t.0