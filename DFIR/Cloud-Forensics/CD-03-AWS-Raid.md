# Incident Report: AWS Account Compromise (CloudTrail and Splunk)

**Platform:** CyberDefenders, AWS Raid lab (Cloud Forensics)  
**Tools:** Splunk, AWS CloudTrail logs  
**Analyst:** Avneet Singh  

## 1. Executive Summary

AWS CloudTrail logs were analysed in Splunk to investigate unauthorized activity in an AWS environment. The attacker compromised the account `helpdesk.luke` through brute force from `185.192.70.84`, then used it to read data from S3 buckets, including `product-designs-repository31183937`, which holds a DWG design file. The attacker also changed the configuration of `backup-and-restore98825501` to allow public access, created the user `marketing.mark` and added that user to the `Admins` group for persistence and privilege escalation.

**Verdict:** True Positive  
**Severity:** Critical. The attacker accessed design data, exposed a backup bucket and gave themselves an administrator account.

## 2. Scope and Environment

| Item | Value |
|---|---|
| Evidence | AWS CloudTrail logs in the Splunk index `aws_cloudtrail` |
| Compromised account | `helpdesk.luke` |
| Attacker source IPs | `185.192.70.84` (primary), `2.57.168.220` (secondary) |

## 3. Investigation

### 3.1 Compromised account
Sign-in events (`eventSource="signin.amazonaws.com"`) were reviewed to identify the account behind the suspicious logins. The compromised account was **`helpdesk.luke`**.

The account was targeted by brute force from `185.192.70.84`: about 9 failed console logins were followed by a successful login at **2023-11-02 09:54:04 UTC**, shortly before the first S3 access.

### 3.2 First access to S3 data
Searching `eventName=GetObject` for this account and sorting by time showed the attacker's first S3 object access at **2023-11-02 09:55 UTC**. In total, the attacker read 8 files across 7 buckets. The source IPs varied within the `185.192.70.x` range, which suggests a VPN or proxy and would make blocking by a single IP less effective.

![First GetObject event](Screenshots/aws1.png)

### 3.3 Sensitive design file
Among the buckets the attacker read from, `product-designs-repository31183937` contained a DWG (CAD design) file, which is likely valuable intellectual property.

![GetObject events showing the DWG file](Screenshots/aws2.png)

### 3.4 Public exposure of a bucket
Searching `eventName=PutBucketPublicAccessBlock` showed the attacker changing the public access settings of **`backup-and-restore98825501`**. This weakens protection on backup data and could expose it to the internet.

![PutBucketPublicAccessBlock event](Screenshots/aws3.png)

### 3.5 Persistence and privilege escalation
- `eventName=CreateUser` showed the attacker creating the account **`marketing.mark`**.
- `eventName=AddUserToGroup` showed that account being added to the **`Admins`** group, giving it administrator privileges.

![CreateUser and AddUserToGroup events](Screenshots/aws4.png)

## 4. Timeline (UTC)

| Time | Event |
|---|---|
| 2023-11-02 09:54:04 | Successful console login to `helpdesk.luke` after about 9 failures |
| 2023-11-02 09:55 | First S3 object access by `helpdesk.luke` |
| `[add]` | Public access settings changed on `backup-and-restore98825501` |
| `[add]` | User `marketing.mark` created |
| `[add]` | `marketing.mark` added to `Admins` |

## 5. Indicators of Compromise

| Type | Value | Context |
|---|---|---|
| Compromised user | `helpdesk.luke` | Account used by the attacker |
| Attacker-created user | `marketing.mark` | Persistence account |
| IAM group | `Admins` | Group the new account was added to |
| S3 bucket | `product-designs-repository31183937` | Contains the DWG file accessed |
| S3 bucket | `backup-and-restore98825501` | Public access settings changed |
| IP | `185.192.70.84` | Primary attacker IP, brute force source |
| IP | `2.57.168.220` | Secondary attacker IP |
| IP range | `185.192.70.x` | Addresses used for S3 access |

## 6. MITRE ATT&CK Mapping

| Technique | Evidence |
|---|---|
| T1110 Brute Force | About 9 failed logins before a successful one |
| T1078.004 Valid Accounts: Cloud Accounts | Use of the compromised `helpdesk.luke` account |
| T1530 Data from Cloud Storage | `GetObject` requests on S3 buckets |
| T1562 Impair Defenses | Public access settings changed on a bucket |
| T1136.003 Create Account: Cloud Account | Creation of `marketing.mark` |
| T1098 Account Manipulation | `marketing.mark` added to `Admins` |

## 7. Recommendations

- **Contain:** Block the attacker IPs and range, disable `helpdesk.luke` and `marketing.mark`, revoke their access keys and sessions, and restore the S3 public access block on `backup-and-restore98825501`.
- **Investigate:** Review everything the attacker accessed, especially the DWG file, and check for other changes made with these accounts.
- **Fix:** Enforce MFA for all users, use strong unique passwords with lockout rules, apply least privilege so help desk accounts cannot reach design data, and enable S3 Block Public Access at the account level.
- **Detect:** Alert on repeated failed console logins, `CreateUser` and `AddUserToGroup` events, `PutBucketPublicAccessBlock` changes, and S3 access outside normal behaviour.

## 8. What I Learned

This lab showed how CloudTrail and Splunk can reconstruct an attack in a cloud account, from the first login to persistence. I practised narrowing a large log set by event type, account and time. I got stuck finding the DWG file, and solved it by filtering the S3 `GetObject` events for that file type and checking which bucket held it.
