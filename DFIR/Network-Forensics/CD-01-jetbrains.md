# JetBrains

> Platform: CyberDefenders
> Category: Network Forensics
> Difficulty: Easy
> Tools: Wireshark

---

# Scenario
This investigation analyzes a simulated web server compromise provided by CyberDefenders.

A web server was compromised after an attack exploited a vulnerability to upload web shells and
gain unauthorized access. Once control of the server was established, the attacker used the compromised 
host to perform additional malicious activities, including data manipulation.
As the incident responder, the objective of this investigation is to analyze the provided network capture (PCAP),
reconstruct the attack timeline, identity the attacker's technique and tools, and assess the overall impact
of the compromise.

# Objectives

- Determine the attacker's IP
- Identify the version of the webserver
- Identify the CVE number corresponds to the vulnerability attacker exploited
- Credentials of the account created by the attacker
- Attacker uploaded a webshell identify the file uploaded by the attacker
- Determine the time when attacker executed the first command
- Attacker Tampered with text file containing admin credentials what new credentials did the attacker add
- Mitre Technique ID (For tampering with files and data)
- Command used by the atacker to escape the container 
