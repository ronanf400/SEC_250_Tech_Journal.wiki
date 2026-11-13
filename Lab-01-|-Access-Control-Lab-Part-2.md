IPs:
* Win: 10.0.17.19
* Kali: 10.0.17.25

# Deliverable 1:
### More Network Access Control:
* Open Windows Firewall Advanced Settings
* Look at the top of the window

1. Inbound connections are blocked for every profile
2. This makes sense to be default because most users don't need inbound connections

# Deliverable 2:
### More Network Access Control cont.:
* Create a new inbound rule to block Remote Desktop
  * New Rule → Port → TCP → Specific port: 3389
  * Block the connection → All profiles → Name it "Block RDP"
* Create a new inbound rule to block a specific neighbor's IP completely:
  * New Rule → Custom → All programs
  * Any protocol → Scope tab
  * Under "Remote IP address" → "These IP addresses" → Add [neighbor's IP]
  * Block → All profiles → Name it "Block [Neighbor 2’s Name]"

<img width="603" height="67" alt="image" src="https://github.com/user-attachments/assets/0514c9d9-c993-4b30-9d94-1c8df38fc155" />

# Deliverable 3 + 4:
### More Network Access Control cont.:
* Test both rules:
  * Both neighbors should now attempt an RDP session to the middle computer
  * Enable the two “File and Printer Sharing (Echo Request - ICMPv4-in)” rules
  * Have the blocked IP  attempt to ping the middle computer

<img width="509" height="422" alt="image" src="https://github.com/user-attachments/assets/981aeb60-d2bd-480a-8147-d5c928dd232a" />
<img width="555" height="126" alt="image" src="https://github.com/user-attachments/assets/af1c43b9-2d72-40ab-aeae-db4b2a7058e9" />

* RDP image was taken from group chat's attempt earlier in the week because Kali Linux's RDP client doesn't work.

# Deliverable 5:
* Delete/disable all your custom rules before continuing
### Log Correlation & Attack Timeline:
* Have a Neighbor 1 perform these actions in order:
  * Successfully access your web1.html three times
  * Try to RDP with wrong password three times
  * Successfully RDP with correct credentials one time
  * Access your web1.html once more while RDP'd in
  * (We will pretend that Kali failed all but action 1 due to technical limitations)
* Now re-enable your firewall rule blocking port 80 and your rule blocking RDP
* Have Neighbor 2:
  * Attempt to access your web1.html five times
  * Attempt RDP two times
* Review and analyze IIS logs
  * Open File Explorer and navigate to: C:\inetpub\logs\LogFiles\W3SVC1\
  * Open the most recent log file (named with today's date, format: u_exYYMMDD.log). You can open this in Notepad. It will show all HTTP requests to your web server
  * Look for columns including:
    * date and time - when the request occurred
    * c-ip - client IP address (who made the request)
    * cs-uri-stem - the file requested (like /web1.html)
    * sc-status - HTTP status code (200 = success, 404 = not found)
* Review and analyze logs in Windows Event Viewer
  * Right click on the start menu
  * Choose Event Viewer from the menu
  * Navigate to: Windows Logs → Security
  * Click Filter Current Log in the right panel
  * In the Event IDs field, type: 4624,4625 and click OK
    * Event ID 4624 = Successful login
    * Event ID 4625 = Failed login attempt
  * Look for these details in each event:
    * Date and Time
    * Source Network Address (the IP trying to connect)
    * Logon Type (Type 3 or Type 5 = Network Login)
    * Account Name (username used)

Attack Timeline: 
2026-09-13 00:05:56 GET /web1.html Success IIS Log Status 200, User Agent: Mozilla/5.0
2026-09-13 00:06:10 GET /web1.html Failure IIS Log Status 304, User Agent: Mozilla/5.0
2026-09-13 00:06:13 GET /web1.html Failure IIS Log Status 304, User Agent: Mozilla/5.0
2026-09-13 4:00 pm EST RDP Attempt x 3 Failure Consult the image bellow Failure to initialize NLA, Failure to connect, 

<img width="624" height="148" alt="image" src="https://github.com/user-attachments/assets/b6306ae0-21e3-4285-875a-23ec28afa199" />

# Deliverable 6:
* HTTP activity shows up in IIS logs, but not in Event Viewer.
* RDP and activities caused by the system/user (ex: Easy Anti Cheat bluescreening the computer) appear in Event Viewer but not IIS logs.
* Kali Linux's blocked web attempts appeared in my logs because I specifically blocked the ip of the Kali Linux vm.
* If I saw 50 Event ID 4625 entries within 2 minutes, it indicates that someone really wants to rdp into my computer.
* I would investigate after 15 failed logins within a short period of time.






rdesktop doesn't work for RDP without disabling scary sounding things in Windows, OffSec pls fix.