Instance ID: 396239513280095147925436646758749334536
Accounts:
* roryknight
* roaringfraud

### Web Security Lab
* In a web browser, navigate to https://google-gruyere.appspot.com/. Click "Continue" at the bottom of the page, and keep this page open in a tab, since it's Gruyere's own walkthrough and it's got hints and solutions for extra challenges later on.
* In a new tab, open https://google-gruyere.appspot.com/start and click the start button. Gruyere spins up a private, sandboxed copy of the app just for you and redirects you to a URL like https://google-gruyere.appspot.com/<a-long-instance-id>/.
* Write down your instance id somewhere handy: a sticky note, a scratch doc, whatever works. You'll be pasting it into a lot of URLs below, and nobody wants to retype that number from memory.
* Click "sign up" in the top right corner of Gruyere. Create two accounts with basic, memorable credentials. You'll use both later on.
* Sign into one of your accounts and click "New Snippet" in the top toolbar. Post a snippet with a simple sentence about anything, just so you get a feel for how the app normally works.
<img width="1916" height="910" alt="image" src="https://github.com/user-attachments/assets/8b6ab5a0-4ccb-44af-a607-c882cd47ff0c" />

# Challenge 1: File Upload XSS:
We trust files more than we probably should. If a website lets your browser run an uploaded file as if it belongs to the site, what stops you from uploading malicious code?

1. Open a plain text editor (Notepad, TextEdit, VS Code, whatever you've got) and create a new file named poc.html with exactly this in it:
  * `<script> alert(document.cookie); </script>`
2. In Gruyere, click "Upload" in the top menu and upload poc.html.
3. Gruyere will give you a confirmation page with a direct link to your file, something like https://google-gruyere.appspot.com/<instance-id>/<your-username>/poc.html.

<img width="1919" height="910" alt="image" src="https://github.com/user-attachments/assets/6e507a92-6ad6-4a3f-b97c-fd8428de58dc" />

4. Open that link directly in a separate tab.
<img width="1916" height="1034" alt="image" src="https://github.com/user-attachments/assets/2c942837-064e-4651-ab30-1c164cd0e155" />

Reflection Questions:
* This is A06:2025
* Considering we can execute JS, you could do half the exploits we did in other sections with this singular vulnerability.
* I would limit the allowed file uploads to just image file formats, which many websites already do.

# Challenge 2: Reflected XSS:
Some pages grab a value straight out of the URL and print it right back onto the page, no questions asked. If the site doesn't clean that value up first, whatever you put in the URL runs as code in the browser of whoever opens the link.

1. Visit this URL (swap in your own instance id):
  * `https://google-gruyere.appspot.com/<instance-id>/snippets.gtl?uid=doesnotexist123`
<img width="1815" height="448" alt="image" src="https://github.com/user-attachments/assets/89e0ebbe-1120-448b-88ec-b4e74b64ebd1" />

2. Now try this URL instead:
  * `https://google-gruyere.appspot.com/<instance-id>/snippets.gtl?uid=<script>alert(document.cookie)</script>`
<img width="541" height="187" alt="image" src="https://github.com/user-attachments/assets/e9068cba-9b3a-4d25-b160-5ca08644aa08" />

Reflection Questions:
* This is A05:2025.
* You could create a phishing link with this, or run any code your wanted in the target's web browser.
* I would fix this by making the site clean the url of any unneeded values.

# Challenge 3: Stored XSS:
This time the malicious script gets saved to the database, so it shows up for every future visitor. No link to click, no upload, nothing. Whoever looks at the page next just becomes a victim automatically.

1. Log in with your first account and create a new snippet (Gruyere allows a limited set of HTML tags in snippets; that's the whole attack surface here). Instead of ordinary text, post exactly this as the snippet content:
  * `<b onmouseover="alert(document.cookie)">hover over me</b>`
2. Log in with your second account and view the snippet.
3. Hover your mouse over the bolded text. Don't click, just hover.
<img width="458" height="128" alt="Screenshot 2026-09-14 183332" src="https://github.com/user-attachments/assets/550c3a78-c47c-4dbb-8716-5baf6d684aae" />
<img width="456" height="179" alt="image" src="https://github.com/user-attachments/assets/ac21ceae-74ba-4ece-ad46-c81e7d12cc25" />

Reflection Questions:
* This is A05:2026.
* You once again have the ability to run any code you want on a target's device, this time without sending them anything.
* I would make all posts only be able to use plaintext, mainly because a social media website doesn't need users submitting posts in HTML.

# Challenge 4: Elevation of Privilege:
Some apps let your browser tell the server what role you have instead of the server keeping track itself. If you can edit the message your browser sends, you might be able to edit your own permissions right along with it.

1. Log in and open your profile edit page ("Profile" in the menu). Notice the form only has fields for name, password, icon, website, color, and a private snippet, nothing about being an admin.
2. So if a hidden "admin" setting exists, it isn't in this form. It has to live in the code that handles the request when you hit Update. Go pull up Gruyere's published source and open this file directly:
  * `https://google-gruyere.appspot.com/code/resources/editprofile.gtl`
3. Use Ctrl+F (or Cmd+F) and search that page for is_admin. You'll find code checking whether _cookie.is_admin is true, and further down, a hidden form field the admin version of this page includes that yours doesn't.
<img width="592" height="527" alt="image" src="https://github.com/user-attachments/assets/54d6c619-ec93-4841-81e0-418ad8f46c65" />
<img width="882" height="397" alt="image" src="https://github.com/user-attachments/assets/c0362a4e-b754-40b8-84c0-58c1cd3b72f3" />

4. Now visit this URL (swap in your own instance id):
  * `https://google-gruyere.appspot.com/<instance-id>/saveprofile?action=update&is_admin=True`

5. Nothing will look different right away. Your current session cookie still says you're not an admin. Log out and back in to grab a fresh one.
<img width="688" height="106" alt="image" src="https://github.com/user-attachments/assets/54cb0187-c55e-4520-b383-0ef0494d51aa" />

Reflection Questions:
* This is A01:2025.
* Due to letting a user become admin at will, this impacts everything something could impact.
* I would make turning people admin to not be done via the account settings menu, instead being done through the backend.

# Challenge 5: Cross-Site Script Inclusion (XSSI):
Some endpoints hand back data dressed up to look like a JavaScript file. Browsers don't restrict who can load a <script src=...> tag the way they lock down other kinds of requests, so if that "script" happens to contain your own private data, any other page that knows the URL can pull it in and read it.

1. Go to your profile and create a private snippet. Make sure to save!
2. While logged in, open this URL directly in your browser (swap in your instance id):
  * `https://google-gruyere.appspot.com/<instance-id>/feed.gtl`
3. Take a look at what comes back: it should contain your snippet data, formatted like a script instead of a normal web page.
<img width="1520" height="72" alt="image" src="https://github.com/user-attachments/assets/a1c8b3c7-9580-4562-b8ff-5ec3f14da3d9" />

Reflection Questions:
* This is A07:2025.
* Due to dumping a plaintext version of every snippet posted to the site, it exposes all private snippets which may contain personal info.
* I would add an authentication check for users attempting to access feed.gtl, which would require admin credentials to access.

# Challenge 6: Path Traversal (Information Disclosure):
If a filename comes from something you typed or clicked, and the server just tacks it onto a folder path without double-checking it, then ".." (which just means "go up one folder") can walk your request right out of the folder it was supposed to stay in.

1. Gruyere ships a file called secret.txt one folder above the public files it normally serves.
2. Visit this URL directly (swap in your instance id):
  * `https://google-gruyere.appspot.com/<instance-id>/..%2fsecret.txt`
<img width="840" height="138" alt="image" src="https://github.com/user-attachments/assets/49b4b97d-aa50-429a-ae25-ce2e1f9f78c2" />

Reflection Questions:
* This is A07:2025.
* You can access any file on the server, even if its secret.
* I would remove any `..%2f` found in the url, and make any files like secret.txt unexposed to the internet.

# Challenge 7: Configuration / Information Disclosure:
Debug pages that were handy for a developer during testing sometimes get left in the app when it ships, and they usually show way more than any normal page would.

1. Visit this URL on your own instance (swap in your instance id):
  * `https://google-gruyere.appspot.com/<instance-id>/dump.gtl`
<img width="1013" height="788" alt="image" src="https://github.com/user-attachments/assets/5656c288-ff1e-4153-a729-c00fd2a24204" />

Reflection Questions:
* This is A08:2025.
* The database can be dumped by any user at will in plaintext, thus exposing any information stored on the server.
* I would remove the debug page that let users dump the database at will.

# Challenge 8: Code Execution (Template Injection):
Gruyere builds its pages with a template engine, basically a system that fills blanks in a page with real data. Gruyere has a specific bug where a piece of that filled-in data gets run back through the template process a second time. So if what you typed happens to look like a template instruction, it gets carried out as one. Plain text you typed turns into a command the server runs. This whole bug class is called server-side template injection, and it's behind some of the nastiest real-world remote code execution vulnerabilities out there.

1. Log in and open your profile edit page.
2. In the "Private Snippet" box, instead of ordinary text, type exactly this:
  * `{{_db:pprint}}`
3. Click Update to save it.
4. Go back to your profile page and take another look.
<img width="724" height="246" alt="image" src="https://github.com/user-attachments/assets/c5e02a0d-3e18-480c-bc41-6d1acc05152f" />

Reflection Questions:
* This is A05:2025.
* Considering you can dump the database in plaintext, any information on the server is public.
* I would remove the private snippets feature because it has become a major issue, alongside making all posts only plaintext.

# Challenge 9: Denial of Service (Quit the Server):
Some admin or maintenance actions are just sitting there as ordinary links, with no extra confirmation or login check. If anyone can visit that link, anyone can use it to take the whole app down for every user on that instance.

1. Log in as an admin (from Challenge 4) and open the server management page.
2. Notice a "quit the server" link sitting right next to "reset the server", both are just links, no extra login step, no confirmation.
3. Go ahead and click "quit the server."
<img width="1201" height="304" alt="image" src="https://github.com/user-attachments/assets/69fd382e-aeb9-49b3-9bcc-50eea670b0a5" />
<img width="488" height="258" alt="image" src="https://github.com/user-attachments/assets/ee485aa9-a80c-4772-a3b5-21875d2a87f4" />

Reflection Questions:
* This is A07:2025.
* You can just shut down the sever, and no one can use it until an admin turns it back on.
* I would require the password of the user named administrator to shut down the server, which said password also would be randomly generated.

# Wrap-Up:
* Bugs 1, 3, 4, 7, 8, and 9 could have been discovered by developers reviewing the code prior to shipping.
* Bugs 2, 5, and 6 would only show up when the app was attacked during runtime.
* I would make sure every link in Gruyere was cleaned of unneeded values before grabbing anything from the url. As the most damage was done by a bug that used a url value to give users admin permissions at will.