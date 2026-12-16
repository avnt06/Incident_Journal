# Incident Report: JetBrains TeamCity Web Server Compromise
 
**Platform:** CyberDefenders, JetBrains lab (Network Forensics)  
**Tools:** Wireshark  
**Analyst:** Avneet Singh  
 
## 1. Executive Summary
 
A packet capture was analysed to investigate a compromise of a JetBrains TeamCity server. The attacker at `23.158.56.196` exploited `CVE-2024-27198` (an authentication bypass) in TeamCity `2023.11.3`, authenticated to the server, uploaded a web shell package `NSt8bHTg.zip`, falsified stored admin credentials and used Docker in an attempt to gain host access.
 
**Verdict:** True Positive  
**Severity:** Critical, because the attacker ran commands and issued Docker commands aimed at full host access.
 
## 2. Investigation
 
### 2.1 Attacker and vulnerable service
- **Attacker IP:** `23.158.56.196`
- **Service version:** TeamCity `2023.11.3`
- **Vulnerability:** `CVE-2024-27198`
 
### 2.2 Authentication
The attacker authenticated using HTTP Basic Authentication with `c91oyemw:CL5vzdwLuK`. Basic Authentication is only Base64-encoded, so the credentials can be read from unencrypted traffic.
 
### 2.3 Persistence
The attacker uploaded `NSt8bHTg.zip` as a TeamCity plugin and ran commands through `/plugins/NSt8bHTg/NSt8bHTg.jsp`. The first command (`ls`) followed the plugin being loaded at 08:03:08 UTC.
 
![Plugin loaded and first web shell command](Screenshots/jetbrain1.png)
 
### 2.4 Data manipulation
The attacker wrote false admin credentials (`a1l4m:youarecompromised`) to `/tmp/Creds.txt` through the web shell (response at 08:13:56 UTC).
 
![False credentials written to Creds.txt](Screenshots/jetbrain2.png)
 
### 2.5 Container activity and escape
The attacker tried to start a privileged container through the web shell (response at 08:19:14 UTC):
 
```
docker run --rm -it --privileged ubuntu
```
 
![Privileged container command](Screenshots/jetbrains_3.png)
 
The attacker also ran a command that mounts the host filesystem and changes root into it:
 
```
docker run --rm -it -v /:/host ubuntu chroot /host
```
 
## 3. Timeline (UTC, 30 June 2024)
 
| Time | Event |
|---|---|
| 08:03:08 | Malicious plugin loaded, followed by the first command `ls` |
| 08:13:56 | False credentials written to `/tmp/Creds.txt` |
| 08:19:14 | Privileged Docker container command sent |
 
## 4. Indicators of Compromise
 
| Type | Value |
|---|---|
| Attacker IP | `23.158.56.196` |
| Web shell | `NSt8bHTg.zip` |
| Account used | `c91oyemw` |
| Modified file | `Creds.txt` |
 
## 5. MITRE ATT&CK Mapping
 
| Technique | Evidence |
|---|---|
| T1190 Exploit Public-Facing Application | TeamCity exploitation |
| T1505.003 Web Shell | Uploaded web shell |
| T1611 Escape to Host | Docker mount and chroot |
| T1565.001 Stored Data Manipulation | False credentials written to `Creds.txt` |
 
## 6. Recommendations
 
- **Contain:** Isolate the server and host, remove the web shell and any unknown accounts or plugins, and rotate all credentials and tokens.
- **Fix:** Upgrade TeamCity to a patched version, restrict access to it, and do not give containers access to the Docker socket or privileged mode.
- **Detect:** Alert on new TeamCity accounts or plugin uploads, commands spawned by the web server, and Docker commands that mount the host root.
 
## 7. What I Learned
 
This lab showed me how one unpatched, internet-facing CI/CD server can lead to full host compromise. I practised following an attack through HTTP traffic in Wireshark, from exploitation to a web shell and a Docker escape. I also learned that unencrypted traffic can expose credentials and commands, which makes packet captures very useful evidence.
 
It was a fun challenge. I got stuck on some questions, researched them and moved forward with more confidence.
 
