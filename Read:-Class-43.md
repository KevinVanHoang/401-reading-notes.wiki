# Readings: Sniffing and Evasion

[What is a Sniffing Attack in System Hacking?](https://www.geeksforgeeks.org/what-is-sniffing-attack-in-system-hacking/)


## Explain a Sniffing attack using non-technical terms.
* Imagine you're sending secret messages to your friend through postcards. Each postcard contains your message written in code. Now, a sniffer is like a sneaky person who intercepts these postcards before they reach your friend. They use a special tool to read the code and understand your secret messages. Once they know what you're saying, they can use this information to their advantage, like pretending to be you or accessing things they shouldn't.

## What are the two types of sniffing attacks and what are some pros and cons of each approach?
    Passive Sniffing:
        Pros: It's stealthy and doesn't disrupt network traffic. Attackers can quietly collect data without raising suspicion.
        Cons: It's limited to gathering information from unencrypted traffic. It may not capture all relevant data if encryption is used.

    Active Sniffing:
        Pros: It allows attackers to modify or inject data into the network traffic, potentially gaining more control over the network.
        Cons: It's more detectable and can disrupt network operations. There's a higher risk of being detected by security measures.

## How does encryption protect traffic against sniffing attacks?
* Encryption scrambles the data being transmitted, making it unreadable to anyone without the proper decryption key. When data is encrypted before being sent over a network, even if a sniffer intercepts it, they won't be able to understand the contents without the decryption key. This protects sensitive information from being compromised during transit and effectively prevents sniffing attacks from extracting usable data.

