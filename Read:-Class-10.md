# Readings: Public Key Infrastructure (PKI)
[What is Public Key Infrastructure (PKI)](https://www.ssh.com/pki/)


## Name the three main components which make up PKI.

    a. Entities (users, devices, programs, etc.) that have cryptographic keys.
    b. Certificate Authorities (CAs), which are trusted parties that digitally sign documents certifying the association of a key with a particular entity.
    c. Certificates, which are the digitally signed documents that link a cryptographic key to a specific entity.

## How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
* To explain to a non-technical friend, PKI plays a crucial role in protecting the communication between your browser and a web server. Imagine PKI as a system of digital IDs for websites. When you connect to a secure website (one that starts with "https://"), PKI ensures that the website is who it claims to be. Just like you might show your ID to prove your identity, websites use certificates (digital IDs) issued by Certificate Authorities. Your browser checks these certificates to confirm the website's authenticity, preventing malicious parties from pretending to be the site you intend to visit. Additionally, PKI helps encrypt the data exchanged between your browser and the website, ensuring that sensitive information remains secure during transmission.

## What is the main weakness of the PKI architecture?
* The main weakness of the PKI architecture is that any certificate authority can sign a certificate for any person or computer. This vulnerability arises because certificate authorities, which are responsible for verifying the association between keys and entities, can be located in different countries with varying levels of trustworthiness. Some governments may influence or coerce certificate authorities to issue certificates for entities they shouldn't vouch for. This opens the door for potential misuse, such as espionage, malware injection, and forgery of messages or evidence by intelligence agencies or other malicious actors. Therefore, there is a risk associated with placing unlimited trust in certificates from public certificate authorities.
