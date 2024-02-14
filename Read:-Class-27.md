# Readings: Persistence
[PowerShell Empire No Longer Maintained](https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/)

* While no longer maintained by its original creator as of writing, PowerShell Empire has been forked many times and was used by nation state actors from 2015-2019. The PowerShell Empire project is now actively maintained by BC Security. As you read this article, take note of its original purpose as well as the tactical advantages offered to its users.

## What is one of the major advantages of PowerShell Empire?
* One of the major advantages of PowerShell Empire is its use of encrypted communication with the command and control server, making it difficult to detect its traffic, especially in large networks.
## What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
* Some of the APT groups known to use PowerShell Empire include Hades (used in the Olympic Destroyer campaign during the 2018 Winter Olympics in South Korea) and FIN7 (used alongside the Cobalt Strike threat emulation software). The use of PowerShell Empire typically falls into the "Command and Control" phase of the Cyber Kill Chain.
## What are the four main components needed to pull off an attack using PS Empire?
The four main components needed to pull off an attack using PowerShell Empire are:

    1. The Empire framework itself, which provides the infrastructure and functionality for post-exploitation activities.
    2. A compromised host with an agent planted on it, allowing control by the attacker.
    3. Encrypted communication with the command and control server to maintain stealth and evade detection.
    4. Various exploit modules within the framework for executing specific hacking tasks and achieving objectives.
