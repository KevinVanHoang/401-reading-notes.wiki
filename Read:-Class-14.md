# Readings: Intrusion Detection and Prevention Systems (IDS/IPS)

[The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)



## List 2 differences between firewalls and an IDS?
    Functionality: 
       Firewalls primarily act as a barrier between a trusted internal network and untrusted external networks, controlling incoming and 
       outgoing traffic based on predetermined security rules. On the other hand, an IDS (Intrusion Detection System) is focused on monitoring network or 
       system activity for signs of potential threats or security breaches, without directly blocking traffic.

    Response to Threats: 
       Firewalls can block or allow traffic based on predefined rules, providing a proactive defense against unauthorized access. In contrast, an IDS 
       passively monitors network traffic, identifying and alerting administrators to potential security incidents or anomalies without actively blocking 
       traffic.

## Under what circumstances would you choose a network-based IDS over a host-based IDS?
A network-based IDS (NIDS) would be preferred over a host-based IDS (HIDS) in scenarios where:

    Broader Network Monitoring: 
       You need to monitor network traffic across multiple hosts or devices within a network segment. NIDS can provide a centralized view of network 
       activity without requiring software installation on individual hosts.

    Real-time Detection of Network Threats: 
       NIDS excels at detecting network-based threats in real-time by analyzing packet headers and payloads as they traverse the network. This is 
       particularly useful for identifying attacks targeting specific network vulnerabilities or anomalies in network traffic patterns.

    Lower Deployment and Maintenance Overhead: 
       Implementing a NIDS typically requires less effort and overhead compared to deploying and managing host-based solutions on individual devices. 
       NIDS sensors can be strategically placed within the network infrastructure to monitor traffic efficiently without impacting host performance.

## Name 3 major drawbacks of a NIDS?
    Inability to Prevent Incidents:
       Unlike intrusion prevention systems (IPS), which can actively block malicious traffic, NIDS only provide detection 
       capabilities and do not directly prevent or mitigate security incidents. Organizations relying solely on NIDS may face challenges in promptly 
       responding to detected threats.

    Need for Skilled Personnel: 
       Effective administration and response to NIDS alerts require experienced security personnel who can analyze and interpret the detected threats 
       accurately. Without knowledgeable staff, organizations may struggle to leverage the full potential of their NIDS deployment.

    Limitations in Decrypting Encrypted Traffic: 
       NIDS are unable to inspect encrypted network traffic without access to decryption keys, limiting their effectiveness in detecting threats hidden 
       within encrypted communications. As encryption becomes more prevalent, NIDS may encounter difficulties in identifying and mitigating encrypted 
       threats effectively.