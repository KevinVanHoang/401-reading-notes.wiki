# Readings: Pass the Hash with Mimikatz
[What is Mimikatz?](https://www.varonis.com/blog/what-is-mimikatz/)


## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
* **Pass-the-Hash (PtH):** Mimikatz can extract hashed credentials stored in memory and use them to authenticate to other services or systems without needing to know the plaintext password.

* **Pass-the-Ticket (PtT):** This technique involves extracting Kerberos tickets from memory and using them to gain unauthorized access to other resources.

* **Over-Pass-the-Hash (Pass-the-Key):** It allows the extraction and manipulation of Kerberos tickets in order to impersonate other users and gain unauthorized access.

* **Pass-the-Cache (PtC):** Mimikatz can extract cached credentials from memory and use them to authenticate to systems, potentially granting unauthorized access.

* **Pass-the-Certificate (PtCrt):** This involves extracting X.509 certificates and private keys from memory, allowing attackers to impersonate legitimate users or services.

* **Pass-the-LsaSecret (PtLSASS):** Mimikatz can extract plaintext credentials and other sensitive information stored in the Local Security Authority Subsystem Service (LSASS) process memory.

## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
* **Implement Credential Guard:** Credential Guard protects against credential theft by utilizing virtualization-based security to isolate secrets such as NTLM hashes, Kerberos tickets, and plaintext credentials from the rest of the system. This prevents Mimikatz from accessing sensitive credentials stored in memory.

* **Use Credential Isolation:** By isolating and restricting access to sensitive credentials and authentication tokens, organizations can minimize the impact of credential theft attacks like those performed by Mimikatz. This involves limiting the exposure of credentials and enforcing strict access controls.

* **Enable LSA Protection:** LSA Protection, also known as Protected Process Light (PPL), enhances the security of the Local Security Authority (LSA) process by preventing unauthorized access to its memory. This helps mitigate Mimikatz attacks by making it more difficult for attackers to extract plaintext credentials from memory.

* **Regularly Update and Patch Systems:** Keeping systems up-to-date with the latest security patches and updates helps to address known vulnerabilities that could be exploited by Mimikatz and other credential theft tools. This reduces the likelihood of successful attacks and strengthens overall security posture.