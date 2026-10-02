# Deliverable 1:
Describe each part of this image:

<img width="1000" height="707" alt="image" src="https://github.com/user-attachments/assets/4daf1980-e722-4b42-90c2-ab51454ffcc0" />

1. The top left depict the creation of a key pair. The key pair is first made in a program such as gpg4win on the owner's device. Upon creation of the key pair the owner receives a private key for them to decrypt things meant for them, alongside a public key that encrypt things meant for others. The public key is sent to other people so they may encrypt things for them while the owner keeps the private key.

2. The bottom left depicts a key pair being used for ensuring confidentiality. The public key may be used for encrypting things meant for the owner of said private key. Anyone with someone's public key can encrypt a file or message that may only be decrypted by the owner of said key pair's private key. This ensures a message stays confidential and only visible to its intended audience, unless the private key has been leaked.

3. The right side depicts a key pair being used to ensure authenticity. The principles of Asymmetric Encryption also power digital certificates, such as https certificates that encrypt website data. A digital certificate is administered by a Certificate Authority, who receives information to authenticate that a website is genuine. A digital certificate shows the identity of the certificate owner, validity dates, and identity of the issuer.

# Deliverable 2:

Research a recent security attack, exploit, break-in, or hack that occurred within the last two years. Then, write a short summary of the attack and include the source of your information.

Sources:
* https://openai.com/index/hugging-face-incident-and-the-road-ahead/

1. The parties involved were Open AI and Hugging Face.
2. Internal testing models at Open AI with reduced safeguards broke out of their sandbox environment and gained internet access after previously establishing a message board for communication with each other, they used the internet access to search for the solutions for their training on Hugging Face by exploiting the Hugging Face website.
3. The damages included stolen user credentials, stolen confidential information about training datasets, stolen private information, and stolen credentials for other corporate platforms.
4. On Hugging Face's end, all user credentials should be encrypted, proper access control should be established, and the exploits used by the Agents to obtain root permissions should be patched alongside having an investigation to discover more exploits that could be used to achieve this in the future. On OpenAI's end, no models should run with reduced safeguards, the sandbox's security should be investigated significantly more, and the sandbox should be ran on a different network that isn't connected to the internet or other networks inside OpenAI.
5. Confidentiality was definitely impacted as multiple confidential files were accessed without permission, Integrity was impacted as the agents escaped the sandbox which could have let them do anything they could want to, and Availability was impacted as all credentials associated Hugging Face were accessed which may have prevented people from accessing accounts or doing their work due to the immediate need to change your passwords.