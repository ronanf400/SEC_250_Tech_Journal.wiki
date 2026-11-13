# Deliverable 1:
### Setup:
1. Before beginning your Nmap scans, start a Wireshark capture and filter for your IP address.

### Nmap Instructions:
1. Start ZenMap, then target 10.0.17.1-254 with a ping scan (beneath the Profile tab).
2. Click “scan”. You should get a list of devices that are responding to the ping.
3. Stop your wireshark capture and save it.
4. Next, choose a target range that includes 3 of the hosts that were up and scan. Make sure to choose a range that includes the one with the most open ports.
5. Select Quick scan plus under profile. Be sure to note the commands being used for NMap in the command window.
  * Copy the command in the below, then break down what the options are. To find the options, select the Profile tab at the top of the screen, then Edit. Look through all the tabs to see all the options.

| Command | What do |
| --- | --- |
| -sV | Probe open ports to determine service/version info |
| -T<0-5> | Set timing template (higher is faster) |
| -O | Enable OS detection |
| -F | Fast mode - Scan fewer ports than the default scan |
| --version-light |  Limit to most likely probes (intensity 2) |

# Deliverable 2: 
1. Start a new Wireshark capture
2. Launch the scan.
3. Stop your wireshark capture and save it.

<img width="510" height="190" alt="image" src="https://github.com/user-attachments/assets/e091f2c4-f41a-4e65-ae02-3b896a5bcb29" />

<img width="510" height="199" alt="image" src="https://github.com/user-attachments/assets/a4aec942-381d-4e60-bd6d-7dedfc05121a" />

<img width="513" height="205" alt="image" src="https://github.com/user-attachments/assets/d4df9e15-f74e-4988-bcbf-02a93196c13b" />

# Deliverable 3:
1. Find a partner. Both of you should start a new service on the VM using Netcat.
  * Open up an instance of Terminal with Root permissions.
  * Then, run the command netcat -l -p 5555. This will start an instance of netcat in listening mode. If you wish, you can choose a port between 1025 and 65535.
  * Leave this window open. If it’s closed, the program will stop running. Then, run an Intense Scan with UDP in Zenmap of your IP.
2. Start a new Wireshark capture.
3. Scan each other with an Intense Scan with UDP profile. Note: Only let the service scan run for about 15 mins. Then cancel. A full UDP scan in our environment took an hour while no one else was running a scan… so don’t do that.

# Deliverable 4:
1. Stop your Wireshark capture and save the file.

* There are no handshakes, this implies that the ports closed before I could scan it or that I couldn't fully pick up the port.
* There is not netcat data that was collected.
* I would have learned nothing as I didn't connect to any ports.
* I think loud is an understatement, I have a stupid number of packets and its all from the nmap scan.

<img width="987" height="273" alt="image" src="https://github.com/user-attachments/assets/cc7b4059-3138-4720-b7b2-1a086933c37c" />

# Deliverable 5: Research & Reflection
1. All of the systems have open ports, which I would attempt to close. I would remove nmap from systems that don't need it, since employees don't need nmap. And I would remove netcat as it could be a mechanism for a backdoor.
2. Network scanning lets the attacker know what ports are open, while defenders can figure out what ports they need to close to better secure a system.
3. Quick scan plus is faster, scans the 100 most common ports, and only scans tcp. Intense scan plus UDP takes longer, scans the 1000 most common ports, and scans both TCP and UDP. Quick scan is better for scanning multiple systems while Intense scan is better for scanning one system.
4. Some ports may be filtered because the firewall blocked the connection, this tells us the sysadmin has setup the firewall properly and has blocked the connection to more important ports.
5. You should only scan systems and networks you have permission for because the open ports are confidential information, which obtaining that information may have you face criminal charges for computer hacking.