
# Incident Report: JetBrains TeamCity Web Server Compromise
 
**Platform:** CyberDefenders, JetBrains lab (Network Forensics)  
**Tools:** Wireshark 
**Analyst:** Avneet Singh  
 
## 1. Executive Summary
 
A packet capture was analysed to investigate a compromise of a JetBrains TeamCity server. The attacker at `23.158.56.196` exploited `CVE-2024-27198` (an authentication bypass) in TeamCity `2023.11.3`, authenticated to the server, uploaded a web shell package `NSt8bHTg.zip`, falsified stored admin credentials and used Docker to reach the host filesystem.
 
**Verdict:** True Positive  
**Severity:** Critical, because the attacker ran commands and reached the host filesystem.
 
## 2. Investigation
 
### 2.1 Attacker and vulnerable service
- **Attacker IP:** `23.158.56.196`
- **Service version:** TeamCity `2023.11.3`
- **Vulnerability:** `CVE-2024-27198`
 
### 2.2 Authentication
The attacker authenticated using HTTP Basic Authentication with `c91oyemw:CL5vzdwLuK`. Basic Authentication is only Base64-encoded, so the credentials can be read from unencrypted traffic.
 
### 2.3 Persistence
The attacker uploaded `NSt8bHTg.zip`, a web shell package that gave continued command execution. The first command ran at `2024-06-30 08:03` (UTC).
 
### 2.4 Container escape
Immediately after gaining a shell, the attacker ran:
 
```
docker run --rm -it -v /:/host ubuntu chroot /host
```
 
This mounted the host filesystem and changed root into it, giving full access to the host.
 
### 2.5 Data manipulation
The attacker overwrote the admin credentials in `Creds.txt` with `a1l4m:youarecompromised`. Anyone relying on this file would get false information.
 
## 3. Indicators of Compromise
 
| Type | Value |
|---|---|
| Attacker IP | `23.158.56.196` |
| Web shell | `NSt8bHTg.zip` |
| Account used | `c91oyemw` |
| Modified file | `Creds.txt` |
 
## 4. MITRE ATT&CK Mapping
 
| Technique | Evidence |
|---|---|
| T1190 Exploit Public-Facing Application | TeamCity exploitation |
| T1505.003 Web Shell | Uploaded web shell |
| T1611 Escape to Host | Docker mount and chroot |
| T1565.001 Stored Data Manipulation | False credentials written to `Creds.txt` |
 
## 5. Recommendations
 
- **Contain:** Isolate the server and host, remove the web shell and any unknown accounts or plugins, and rotate all credentials and tokens.
- **Fix:** Upgrade TeamCity to a patched version, restrict access to it, and do not give containers access to the Docker socket or privileged mode.
- **Detect:** Alert on new TeamCity accounts or plugin uploads, commands spawned by the web server, and Docker commands that mount the host root.
 
## 6. What I Learned
 
`This lab showed me how one unpatched, internet-facing CI/CD server can lead to full host compromise. I practised following an attack through HTTP traffic in Wireshark, from exploitation to a web shell and a Docker escape. I also learned that unencrypted traffic can expose credentials and commands, which makes packet captures very useful evidence.this was a fun little challenge i got stuck on some question researched it a bit and moved forward with bit more confidence`
 
- 

## User-Agent Strings

- 

---

# MITRE ATT&CK Mapping

| Technique | ID | Description |

|-----------|----|-------------|

| | | |

---

# Evidence

## Screenshot 1

![Description](assets/screenshot-1.png)

---

## Screenshot 2

![Description](assets/screenshot-2.png)

---

## Screenshot 3

![Description](assets/screenshot-3.png)

---

# Tools Used

- Wireshark
- Brim

---

# Lessons Learned

- Learned how to analyze HTTP traffic.

- Improved Wireshark filtering techniques.

- Learned how to reconstruct an attack timeline.

- Practiced identifying Indicators of Compromise (IOCs).

- Improved understanding of the MITRE ATT&CK Framework.

---

# References

- CyberDefenders

- MITRE ATT&CK

- Vendor Security Advisory
