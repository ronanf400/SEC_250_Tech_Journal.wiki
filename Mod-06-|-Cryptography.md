Secret word is Cameras

# Some Background...
1. There's a lot of terms & processes around Cryptography.
2. We are going to concentrate on the fundamentals.
3. These are often job interview questions.

### Encryption:
Mainly used to protect confidentiality of data, but that's not its only purpose.

* Can be used for integrity + authentication.
* Also used in https, ssh, and many other common areas.

### Cryptology through history:
Some examples of Cryptology from the past:
* Scytale
* Caesar Cypher
* Vigenère Cypher
* Jefferson Disks
* Enigma

Examples not from the west:
* Mid-East
* Japanese Crypto

# The Basics:
* Cryptology is the process of converting plain readable text (plaintext) into a secret unreadable text, called ciphertext.
* The encryption & decryption process is performed using mathematical algorithms and digital keys.

<img width="633" height="156" alt="image" src="https://github.com/user-attachments/assets/a764cf64-5d8d-49c9-a872-537414a5adaa" />

Most algorithm schemes work on either Transposition or Substitution ciphers, or in most modern algorithms, a mix of both.
* Transposition: Bits/Bytes/Characters moved to another location (transported).
* Substitution: Bits/Bytes/Characters substituted for other Bits/Bytes/Characters.
* Modern algorithms use a mix of both.

# Cyrpto Algorithms:
There are 3 types of cryptographic algorithms:
* Symmetric
* Asymmetric
* Hash Functions

<img width="564" height="260" alt="image" src="https://github.com/user-attachments/assets/b75b5444-6b80-49eb-9f0f-5fedf7cf6e4d" />

## Symmetric Key Crypto:
* Symmetric Encryption has one key which ENCRYPTS and DECRYPTS.
* EX: Caesar Cipher - The key is the amount of times a letter sifts in the alphabet.

<img width="482" height="267" alt="image" src="https://github.com/user-attachments/assets/3350de3a-a5d2-4db1-aa08-1719106c7047" />

Two modes of Symmetric Encryption:
* Stream -> encrypting data bit by bit.
* Block -> encrypting data block by block.

<img width="584" height="236" alt="image" src="https://github.com/user-attachments/assets/078652e7-529e-4997-9884-11e6ffe43656" />

### Popular Symmetric Algorithms:
* Stream:
  * RC4: There are others but this is the most popular. (insecure)

<img width="234" height="177" alt="image" src="https://github.com/user-attachments/assets/bf85d6ef-28c7-4075-934d-e7e382a3fac9" />

* Block:
  * DES (insecure, 56 bit)
  * 3DES (insecure, DESx3)
  * AES (current standard, 128, 192, and 256 bit)
  * IDEA 
  * RC5 (upgraded RC4)
  * Blowfish (fast and free alternative)

<img width="339" height="114" alt="image" src="https://github.com/user-attachments/assets/756a46a6-d3e7-49f2-b62b-15e87e799034" />

### Symmetric Main Issues:
* Key Management and Distribution and Authentication: (How do you send the key)
* If the one key gets compromised, then all attached data loses confidentiality.

Solution:
* Key Distribution Center (KDC): trusted third party that generates and distrbutes keys.

<img width="474" height="251" alt="image" src="https://github.com/user-attachments/assets/5326c22d-746d-481a-994f-3181245eac5a" />

## Asymmetric Key Crypto:
Asymmetric Encryption Uses TWO Keys:
* Although mathematically similar, two separate keys are generated.
  * One key is Public: this key can be freely shared with everyone.
  * One key is Private: this key needs to be kept secret at all costs.
* When one key encrypts, then only the other key can decrypt and vice versa. (key pair)

<img width="321" height="183" alt="image" src="https://github.com/user-attachments/assets/5a067df2-26a9-43ba-8a40-c76946668558" />

Asymmetric is the scope of the CIA triad:
Confidentiality and authenticity can happen at the same time on the same piece of data.
* Encrypts the message with the recipient's public key: keeps it confidential.
* Sign it with their own private key: proves authenticity.

<img width="518" height="264" alt="image" src="https://github.com/user-attachments/assets/62c0d45e-3830-4d0b-9aa1-1952d894f473" />

### Popular Asymmetric Algorithms:
Algorithms:
* Diffie-Hellman (Used for key-exchange)
* RSA: Rivest, Shamir, Adleman (Most popular, mainly used in web certs)
* DSA: Digital Signature Algorithm (Used for digital signatures)

Popular Uses:
* SSL/TLS (website certs)
* SSH (remoting into other machines)
* PGP (email encryption)
* Digitally Signed Documents
* Everywhere you see the 'gold lock' on a browser

### Main advantage of Public Keys:
* There are only 2 different but mathematically related keys.
* It is impossible to reverse engineer or uncover the private key with the public key, so there is no fear in sharing public keys.
* Public keys allow for Confidentiality and Authenticity.

### Public + Private Key Assurance:
How are our keys assured? Public Key Infrastructure (PKI):
* Certification Authorities (CA) issue digital certificates which includes info about the public key.

<img width="337" height="188" alt="image" src="https://github.com/user-attachments/assets/d239d8be-9555-4e60-87a4-774320f83dac" />

Think of CA's as a DMV office, which can issue drivers licenses:
* We must verify DMV info to receive our license.
* DMV issues a license with our info + expiry date.
* We use our drivers license for access and authentication.
* Our drivers license can be revoked, renewed, or lost.
  * Our digital certs work the same way.

### Digital Certificates:
Website digital certificates allow for guarantees of identity, and can be viewed on any website.

This digital certificate for Champlain College shows:
* Identity of certificate owner
* Validity dates
* Identity of Issuer

<img width="430" height="356" alt="image" src="https://github.com/user-attachments/assets/a9a3d77c-e62a-4c78-8478-fe58f4ee3c50" />

# Hash Functions:
Uses similar terms: message digest, checksums + One Way Functions ensuring data integrity.

<img width="599" height="273" alt="image" src="https://github.com/user-attachments/assets/de7a455d-a390-4445-a7a6-0ce10aca1ee4" />

### Popular Hashes:
* MD5: Message Digest v5 (Cryptographically broken)
  * Previous versions include MD1, MD2, MD3, and MD4.
* SHA: Secure Hashing Algorithm
  * Many variants of SHA hashes.
  * Typically SHA-256 (256 bits)
* MAC: Message Authentication Code
  * Uses a secret key for integrity and authentication

# Crypto Attacks (Cryptanalysis):
* Ciphertext only: Attacker has only ciphertext and tries to obtain the key.
* Known plaintext: Attacker has some plaintext and uses it to get the key.
* Chosen Plaintext: Attacker uses own plaintext, then encrypts it. then analyzes to determine key from other ciphertext.
* Brute Force: Attacker has only ciphertext and will use every possible combo to crack the key.
* Frequency Analysis: Aims to find common patterns within ciphertext.