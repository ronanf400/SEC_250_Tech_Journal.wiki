Win IP: 10.0.17.22
Kali IP: 10.0.17.25
# Deliverable 1:
### Part 1 - Preparation:
1. Start your Windows VM and change hostname:
  * Right click the Windows Start Menu and select system
  * Under About, click “Rename this PC.” Change the PC to be named Win01-(FIRSTNAME).
2. Reboot your computer to apply changes. After reboot, open PowerShell and run the “whoami” command

<img width="227" height="68" alt="image" src="https://github.com/user-attachments/assets/49e3ab3d-b72e-465a-9bc5-589eba3c6a8a" />

# Deliverables 2-3:
1. Make sure Microsoft IIS is running, and can be reached on your Kali VM by browsing to the Windows IP address in your Kali browser.

### Part 2 - Download nmap and Inspect Firewall Rules:
1. https://nmap.org/download.html - Download latest stable release for Windows on the host machine, & copy it into your Windows VM’s download directory. Ncat MUST be installed!
2. Remember to choose the install location as the downloads folder in the destination folder:
EX: C:\Users\outreach\Downloads\
3. Go through the install setup wizard for Npcap with default options, and finish the installation.
4. Enter PowerShell and start ncat on port 8082 by entering: ncat -l 8082 -k -v
5. Inside the Windows search bar, search for and open Windows Defender Firewall with Advanced Security.

<img width="810" height="622" alt="image" src="https://github.com/user-attachments/assets/e408d308-4cdf-4ee7-a997-820e4cf93c07" />

6. From your Kali VM, attempt to ping your Windows VM: Ping -c1 (Insert-Windows-VM-IP)

<img width="521" height="157" alt="image" src="https://github.com/user-attachments/assets/44e9cf4c-3b42-49b0-98c2-71ad25a348f7" />

# Deliverables 4-6:
### Part 3 - Enabling and Reading Windows Firewall Logs:
1. In Windows Defender with Advanced Security, navigate to properties.
2. Turning on Logging Option 1 - GUI: You will see three tabs: Domain profile, Private profile, and Public Profile. Do the following steps for all tabs:
  * Click Customize under the logging section
  * Set Log dropped packets to Yes
  * Set Log successful connections to Yes
  * Make note of the log file path (default: C:\Windows\System32\LogFiles\Firewall\pfirewall.log)
  * Click OK
3. Turning on Logging Option 2 - PowerShell:
  * Open Powershell as Administrator
  * `Set-NetFirewallProfile -Profile Domain,Private,Public  -LogBlocked True -LogAllowed True -LogFileName “C:\Windows\System32\LogFiles\Firewall\pfirewall.log”`  (Make sure if you have a different default log file you change the Log File Name above.
4. Verify the settings applied: `Get-NetFirewallProfile | select-Object Name, LogBlocked, LogAllowed, LogFileName`

<img width="778" height="163" alt="image" src="https://github.com/user-attachments/assets/1cf496df-9a4e-4f45-aebd-f5d9ea8c5224" />

5. On your Kali VM:
  * Ping your Windows VM 3 times
  * `nmap -p 80,443 <WINDOWS IP>`
6. On your Windows VM:
  * Open Powershell as an Administrator
  * Read the last 30 lines of your firewall log: Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log | Select-String "today's date in this format yyyy-mm-dd” | Select-Object -Last 40

<img width="789" height="633" alt="image" src="https://github.com/user-attachments/assets/079e0d5f-b7c5-47d9-b7cf-380d99d69779" />

No dropped attempts, this is because non of the services used in this "attack" were blocked by the firewall.

# Deliverables 8-11
### Part 4 - Blocking HTTP through Windows Firewall:
1. Create a new rule in Windows Defender Firewall with Advanced Security called “Blocky” with a description of your first and last name. This new rule should block all inbound HTTP Traffic for domain, private, and public.

<img width="886" height="331" alt="image" src="https://github.com/user-attachments/assets/85ef5f7a-44c0-43b3-a930-0b783e443385" />

2. On your Kali VM, test the connection to see if you can access your webpage. It should not work, proving the “blocky” rule is working.

<img width="768" height="589" alt="image" src="https://github.com/user-attachments/assets/48758b2c-733e-44b8-958c-6d0ce94d05e3" />

3. Open Windows Internet Information Services (IIS) application, and in the “sites” folder, right click “Default Web Site” and select “Edit Bindings…”.
4. Click on the port 80 binding for the website, and edit the connection to use port 8888 instead of port 80 for connections.
5. On your Kali VM, try connecting to the site through port 8888.

<img width="1376" height="479" alt="image" src="https://github.com/user-attachments/assets/3a581fc9-6285-4949-a138-1a0b9e2be5ff" />

Port 8888 wasn't blocked because nothing reserved it, so I made a rule that allows it because billions must allow port 8888.

6. Successfully connect to the website using the new port on the Kali VM.

<img width="728" height="576" alt="image" src="https://github.com/user-attachments/assets/b6052c88-0365-47b4-a012-0aa307be97d4" />