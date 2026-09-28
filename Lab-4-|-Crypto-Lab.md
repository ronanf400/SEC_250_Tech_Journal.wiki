# Deliverable 1 + 2:
### Part 1 - Hashes
1. Go to https://gchq.github.io/CyberChef/
2. Under “Input,” type a phrase.
3. Using the search tool, find hashes of the text for the requested algorithms by dragging the operations into the “Recipe” box. An example using Argon2 is below.

<img width="486" height="278" alt="image" src="https://github.com/user-attachments/assets/5318bb87-fd92-4a24-81ce-1f6fd0340257" />
<img width="473" height="270" alt="image" src="https://github.com/user-attachments/assets/5a5d828e-6c98-481e-b0f0-ce8ca495cde1" />
<img width="477" height="269" alt="image" src="https://github.com/user-attachments/assets/3a0766f8-f86f-4758-8674-05c5a4da16c0" />

4. Now we’ll check the integrity of a file using hashes. On your Kali VM, download “Installer” at https://www.kali.org/get-kali/#kali-installer-images.
5. Once that file is done downloading, open a terminal and `cd` to `/Downloads`.
6. Run `ls` to make sure that the file is there.
7. Now, run the command `sha256sum` followed by the name of the file. This should show you the file’s SHA256 hash.
8. Now click the “sum” button on the site you downloaded the file from.

<img width="677" height="411" alt="image" src="https://github.com/user-attachments/assets/c57e90c1-1af9-4f17-bfc7-6cf7fd0524ea" />
The sums match because the files weren't modified during download, thus being the same file.

# Deliverable 3, 4, 5, 6, + 7:
### Part 2 - Base 64:
1. On your Kali VM
2. Create two text files in the `~/Desktop` directory using `nano`.
3. Name these text files part1.txt and part2.txt

<img width="404" height="90" alt="image" src="https://github.com/user-attachments/assets/d6a49134-5b57-4a2b-86c3-25debedd1694" />

4. Open a terminal window and navigate to your `/Desktop` directory where your files were created.
5. Using the built in base64 command we’ll decode these parts, type the command `base64 -d` followed by the filename followed by an > and a new output file name.
6. Do the same for the part2 text file.

<img width="525" height="159" alt="image" src="https://github.com/user-attachments/assets/d6de7d53-3d35-4995-9715-3050d961ad2c" />

7. You might notice they still seem encoded; both pieces might be double encoded!
8. Use the first part of the command to decode our part1decoded.txt and part2decoded.txt again

<img width="317" height="101" alt="image" src="https://github.com/user-attachments/assets/8b16a8a3-4638-43d9-a1eb-37a0852ac3d8" />

The two decoded files appear to be a Wikipedia link.

9. Open a browser of your choice and now combine the two url pieces to find the website.

<img width="1115" height="775" alt="image" src="https://github.com/user-attachments/assets/f2474f20-b619-499f-84cb-64fae70a5585" />

# Deliverable 8, 9 + 10:
### Part 3 - XOR:
1. In your browser, open https://gchq.github.io/CyberChef/.
2. On your desktop, create a file named “secret.txt”.

<img width="274" height="73" alt="image" src="https://github.com/user-attachments/assets/6951c282-7c2c-48e3-a58d-be5e77e62bb4" />

3. In Cyberchef, select the option “Open File as Input”. This is located in the top left.
4. From here, select “XOR Brute Force” and add it to the Recipe column.  Ensure that the Key Length is set to 1.

<img width="484" height="603" alt="image" src="https://github.com/user-attachments/assets/09419927-d512-4582-a08d-d939edb053c9" />

5. Select “Clear Input and Output”, then select “Clear Recipe.”
6. From operations, select “XOR” and drag it to the Recipe Column.
7. For the Key, select “HEX” and type 250. Keep the scheme as Standard. Inside Input, type “Cryptography is fun”.

<img width="1040" height="648" alt="image" src="https://github.com/user-attachments/assets/f23fd850-399f-490d-a9f7-64b19cb5d67b" />

# Deliverable 11-16:
### Part 4 - Public and Private Keys:
1. On your Windows 10 VM, go to https://www.gpg4win.org/. Click on the green download box, then select the $0 option. By default, the website will attempt to get you to pay.
2. When installing Gpg4win, be sure to select all of the components.
3. Once the installation is complete, open Kleopatra. Look under the File tab, then select the option “NewOpenPGP”.
4. Enter your name and email address, ensure the option for a passphrase is selected, then click “OK”. 
5. You’ll be prompted to create a password for the key. Ensure that you will not forget it, or will it be lost.

<img width="927" height="362" alt="image" src="https://github.com/user-attachments/assets/a71d2a3d-0d6e-4efc-8a85-48e6b5247988" />

6. Under File, select the option to backup your Secret Keys, then save your secret key to the Desktop. Name the file your first and last name, formatted as First_Last_SECRET. Save it.

<img width="184" height="360" alt="image" src="https://github.com/user-attachments/assets/2c807401-e3b7-4c0f-b66d-66c47f514d22" />

7. From here on, you’ll need a partner for the task.
8. Export your public key (name it firstname_lastname_PUBLIC), then send it to your partner.

<img width="240" height="191" alt="image" src="https://github.com/user-attachments/assets/645c83e7-dd60-4fb4-95fe-e5b420786ddd" />

9. To add your partner’s public key to your program, go under File and select the option “Import”.

<img width="939" height="253" alt="image" src="https://github.com/user-attachments/assets/89d90106-8cd4-4677-9328-0530c48eeab9" />

10. Create a text file and add a message saying hi to your partner. Then, use Kleopatra’s “Sign/Encrypt” feature to encrypt it with your message.
11. When encrypting, ensure that you’ve selected your partner under “encrypt for others”. If the field is blank, they will not be able to read your message!
12. Send your partner the encrypted message.

<img width="507" height="413" alt="image" src="https://github.com/user-attachments/assets/01967ff1-98fd-4392-ba4d-359d3387012f" />

13. In Kleopatra, select the “Decrypt” option. Ensure you’ve selected your partner’s public key to be able to decrypt the message.

<img width="1023" height="196" alt="image" src="https://github.com/user-attachments/assets/6fbaf225-7b68-43db-b8d6-0889316f28f0" />