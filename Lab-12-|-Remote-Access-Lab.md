IPs:
* Tux: 10.0.17.25
* Win: 10.0.17.22

# Deliverable 1:
## Part 1: Pre-lab checks:
1. Make sure both your Windows and Kali VMs can ping each other
2. Make sure PuTTY is installed on your Windows Machine.
3. On your Linux VM, run the following commands:
  * Sudo apt install remmina remmina-plugin-vnc remmina-plugin-rdp
  * Sudo systemctl start ssh
  * Sudo systemctl enable ssh
4. Check that your Windows Firewall is still Logging: Get-NetFirewallProfile | Select-Object Name, LogBlocked, LogAllowed, LogFileName

<img width="888" height="222" alt="image" src="https://github.com/user-attachments/assets/dd1b7a56-b69a-46b8-9318-010524fe76ff" />

# Deliverables 2-7:
## Part 2: Remotely Accessing Linux via Windows:
1. In your Windows 10 VM, launch Wireshark. Start a capture.
2. Launch PuTTY and insert your Linux IP for port 22, then name & save that session

<img width="455" height="445" alt="image" src="https://github.com/user-attachments/assets/3ebb437a-4cc0-4ccb-a5f7-3c20cb0a6fbd" />

3. Load the SSH stored session that you just created. Trust the Security Alert, and insert Linux’s username and password.
4. In your SSH connection, we’ll execute several commands.
5. Insert the following Linux syntax on a single line, changing the name to match yours: `echo “howdy”; mkdir testdir01; cd testdir01; touch testfile01; echo “Woot, parked some data via one megaline for sec250! -[yourname]” >> testfile01; pwd >> testfile01; date >> testfile01; cat testfile01`

<img width="646" height="139" alt="image" src="https://github.com/user-attachments/assets/011e424e-b0b5-4e3c-adc2-7bd78d31105e" />

* 8 commands were used in the mega line.
* I am currently in testdir01

7. End your Wireshark capture. In your capture, find the default port SSH used.

<img width="939" height="218" alt="image" src="https://github.com/user-attachments/assets/872a0ff4-6450-4b82-9d8b-bdf2460d3a3f" />

* I am seeing the triple handshake with all 3 acks, ssh key exchange that mentions using a hybrid exchange, exchange of general client information, and encrypted packet transmission.

8. When finished, type “exit” to close your Putty’s SSH session.

# Deliverable 8:
## Part 3: Linux Logs for SSH Connection:
* Research how to see SSH event logs on Kali Linux (hint: auth.log doesn’t exist anymore on this system)

<img width="932" height="129" alt="image" src="https://github.com/user-attachments/assets/0a18f163-8381-4374-a417-b07b139fdfd1" />

# Deliverables 9 and 10:
## Part 4: Remotely Accessing Windows via Linux:
1. First, we need to enable Remote Desktop in our Windows 10 VM.
2. In your Firewall, allow apps to communicate through the firewall
3. In your Control Panel, click through “System and Security”, then “System”. Under “Remote Desktop” select the following items:
4. Launch another Wireshark capture on your Windows 10 VM. Filter the display to only show your Linux IP address.
5. On your Linux VM, in the command prompt enter Remmina. This is possible by just entering “remmina” into the command line. FYI: Closing command line will close remmina as well.
6. Insert your Window VM’s IP into Remmina’s Remote Desktop client. You’ll also need to use your username and password for the Windows VM.

<img width="798" height="595" alt="image" src="https://github.com/user-attachments/assets/02d1615f-9177-4053-a08d-f1759f2bcac2" />

7. In Wireshark, find the default port Remmina’s RDP used.

<img width="915" height="217" alt="image" src="https://github.com/user-attachments/assets/f604b586-7470-4931-b688-bcac53c808fe" />

# Deliverables 11-13:
## Part 5: Windows Logs for RDP Connection:
1. Open Event Viewer as Administrator, navigate to the security logs
2. Research the Event code for a Logon in Windows. Find a way to filter by the last hour and find the entry for your RDP connection

<img width="633" height="618" alt="image" src="https://github.com/user-attachments/assets/1950a1a8-3a24-466c-af7c-46815a2ccae1" />

3. Navigate to the Microsoft-Windows-Terminal-Services-RemoteConnectionManager/Operational log
4. Open the Operational Log
5. Filter by the 1149 (if this number doesn’t work, try 21 and 25) Event Code. 

<img width="640" height="636" alt="image" src="https://github.com/user-attachments/assets/847b0b8b-e021-4f41-8d38-e00d61c8454d" />

* Both logs being found means that Champuser was logged into via RDP. If the second log wasn't found it would mean that the login was done without RDP. If the first log wasn't found it would mean that the RDP login attempt failed.