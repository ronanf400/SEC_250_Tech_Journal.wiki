IPs:
* Me: 10.0.17.19
* Gavin: 10.0.17.18
* Jack: 10.0.17.21

# Deliverable 1:
### Enabling Windows Firewall Logs:
* Open “Windows Defender Firewall with Advanced Security” by searching for it in the Windows search bar. Open as administrator.
* Right click on the top most item in the left pain (Windows Defender Firewall with Advanced Security) and select properties. On each profile (Domain, Private, and Public), select “Customize” to configure the logging. Use the following settings:
  * Log dropped packets: Yes
  * Log  successful connections: Yes
  * The rest of the settings can remain. It may be helpful to note where these logs are stored.

### Enabling Windows IIS:
You will enable Windows IIS through Windows features, as well as create and access hosted webpages.
* Open “Windows Control Panel” by searching for it in the windows search bar. Click either “programs” or “programs and features,” then, “Turn Windows features on or off,” where you can enable IIS. 
  * If you are getting hung up by a never ending “searching for required files”, use the following commands as administrator in cmd.
`taskkill /im TiWorker.exe /f net stop wuauserv /y rmdir "%systemroot%\SoftwareDistribution\Download" /s /q del "%ALLUSERSPROFILE%\Application Data\Microsoft\Network\Downloader\qmgr*.dat" /s /f /q cleanmgr /sageset:65535 & cleanmgr /sagerun:65535 ​Dism /Online /Enable-Feature /FeatureName:NetFx3 /All`
* Start up a browser and enter localhost in the URL. You should get the generic splash page for Windows Internet Information Service (IIS). If you ever want to test changes, then use this as a quick spot check.
* Make website in notepad:
* Save it to “C:\inetpub\wwwroot” as “web1.html”
* Test it out by entering localhost/web1.html. You should see your web page
* Now check connectivity to neighbor’s pages by browsing for http://TheirActualIPaddressHere/web1.html.
<img width="1046" height="790" alt="image" src="https://github.com/user-attachments/assets/7e314b6d-9898-465c-b5d0-33959aa9fac5" />

# Deliverable 2:
### Network Access Control:
* Open Windows Firewall, and go to Advanced Settings
* First, you need to disable a pre-defined rule set up to allow all traffic in for IIS. Look at the firewall rules. Find the one labelled World Wide Web Services (HTTP Traffic-IN) and disable it.
* Create a new inbound rule to block the use of port 80 and 443 on your system.
  * Select “New rule,” “port” enter port 80 and 443, “block the connection,” block for domain, private, and public, then name the rule “HTTP” before clicking finish.
<img width="1046" height="789" alt="image" src="https://github.com/user-attachments/assets/4dbead02-579a-4490-8b8a-367eab78b6f1" />

# Deliverable 3:
### Network Access Control: cont.
* Remove your firewall rule, and re-enable the Predefined HTTP rule.
* Make sure your web traffic works again.

### File Level Access Control:
* On the Windows 10 virtual machine, create users:
  * yourself
  * partner 1
  * partner 2
<img width="473" height="415" alt="image" src="https://github.com/user-attachments/assets/8f60817b-4aa6-4256-96c8-90c04e0f7421" />

* Now create a folder under C:\ called “CyberTest”
* For that folder, set the names and permissions as given below:
  * partner 1 (use name) read only
  * partner 2 (use name) read and write
    * Create a document named “SuperSecretPasswordList.txt”, and save it in the folder.
* In order for your neighbors to access the files, enable remote access.
* Enter the IP address of the Win10 VM.
* One neighbor should log in with the Neighbor1 account, and another should log in with the Neighbor2 account. Both accounts should then be used to attempt to edit the document
  * If you get “the connection was denied because the user account is not authorized” error when users try to remote desktop: On the center machine -> Control Panel -> System and Security -> Under System “Allow Remote Access” -> Add user account

Attempt as neighbor one: 
<img width="1056" height="796" alt="image" src="https://github.com/user-attachments/assets/f5ee1faf-729a-4354-a897-33009e8f350c" />

Attempt as neighbor two:
[lost media as jack didn't do his job]

# Deliverable 4: Answer the following questions based on your experience in this lab:
* Why is it important to have multiple layers of access instead of relying on just one? Give a specific example from the lab.
  * Its important to have multiple layers of security as the other users remoted in after failing to http connect.
* When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.
  * You may need to enable http connection in a business so you can show other people your website.
* Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?
  * Said user could do anything they wanted with said folder, such as modify or destroy the data in the folder.
* You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?
  * This is a bad idea as said passwords are easily guessable, instead I would randomly generate passwords.
* Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific.
  * Discord uses both RBAC and DAC, you can set permissions for specific roles or set permissions for specific people in either channels or the entire server.