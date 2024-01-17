# Readings: Data file encryption

[Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

[What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

## You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
    Confidentiality:
        Keep data secret by using strong encryption during file transfers and when storing files on the server.
        Make sure only authorized people can access the data by using robust authentication, and consider adding
        an extra layer of security like 2-factor authentication.

    Integrity:
        Prevent unauthorized changes to files by using special codes (hash functions and digital signatures) during file transfers. This helps ensure 
        files aren't tampered with during the transfer process.

    Availability:
        Make sure the file server is always available by setting up a system that can quickly switch to a backup if something goes wrong (High 
        Availability cluster).
        Plan for common issues like power outages, network problems, or server failures to keep the data accessible.

## Consider using a comprehensive file transfer solution like JSCAPE MFT Server, which includes built-in features for encryption, authentication, integrity checks, and High Availability configurations. Regularly check and update security measures to stay protected against new threats.

    Explain how hashing verifies data integrity using non-technical terms.
        Hashing is like creating a unique fingerprint for a piece of data. Imagine you have a special machine that takes any object and turns it into a 
        unique, fixed-size stamp. This stamp is the hash. Now, if the object changes even a tiny bit, the stamp (hash) changes completely.

        In the digital world, files (like documents or pictures) have their own unique stamps (hashes). When you download a file, you also get its stamp. 
        If someone tries to sneakily change anything in the file during download, even a single letter, the stamp will be totally different. By comparing 
        the stamp you got with the expected stamp (provided by the file's owner), you can be sure the file is exactly as it should be, with no sneaky 
        changes.

## How are hashing and encryption different?
Hashing and encryption are similar in that they both transform data, but they serve different purposes.

    Hashing: Think of it as a one-way process. You take data and turn it into a fixed-size hash. Once hashed, you can't get back the original data. It's 
             like turning your favorite recipe into a secret code; you can't recreate the recipe from the code, but you can still verify if someone 
             messed with your cookies.

    Encryption: This is a two-way process. You have a key that can lock (encrypt) and unlock (decrypt) the data. It's like putting your recipe into a 
                magical box. You lock it with a key, send it to a friend, and they use the key to unlock and read it. It's reversible, unlike hashing. 
                Encryption is more about keeping data confidential and making sure only those with the right key can access it.