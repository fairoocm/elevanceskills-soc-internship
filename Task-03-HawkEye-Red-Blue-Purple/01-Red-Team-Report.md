# HawkEye Lab — Red Team Analysis

**Lab:** CyberDefenders HawkEye  
**Target Host:** BEIJING-5CD1-PC (10.4.10.132, Windows 7 / NT 6.1)  
**Objective:** Analyze how the attacker gained access, ran the payload, and exfiltrated credentials in this scenario.

## Summary
The intrusion follows a straightforward infostealer workflow using an invoice-themed lure against an accounting workstation running Windows 7. After the user downloads and runs the payload (`HawkEye Keylogger Reborn v9`), the malware checks the external IP, gathers saved credentials and mail/browser data, and sends Base64-encoded reports out via SMTP on a 10-minute schedule.

## Attack Chain & MITRE ATT&CK Mapping

| Stage | Technique | Red Team Execution |
| :--- | :--- | :--- |
| Initial Access | T1566.002 (Phishing: Spearphishing Link) | Uses an invoice lure with a link instead of an attachment to bypass basic mail attachment scanning. |
| Execution | T1204.002 (User Execution: Malicious File) | Resolves `proforma-invoices[.]com` (`217.182.138.150`) and downloads `tkraw_Protected99.exe` (`MD5: 71826ba081e303866ce2a2534491a2f7`) over HTTP from LiteSpeed. |
| Discovery | T1016.001 (System Network Configuration Discovery: Internet Connection Discovery) | Queries `bot.whatismyipaddress[.]com` to identify the external NAT IP (`173.66.146.112`) for victim tracking. |
| Credential Access | T1056.001 (Input Capture: Keylogging), T1555 (Credentials from Password Stores) | Targets stored credentials and account data across Chrome, IE, and Outlook (including Bank of America, AOL, and `roman.mcguire@pizzajukebox[.]com`). |
| Exfiltration / C2 | T1071.003 (Application Layer Protocol: Mail Protocols), T1029 (Scheduled Transfer) | Authenticates via `SMTP AUTH LOGIN` to `23.229.162.69` (Exim 4.91) using `sales.del@macwinlogistics[.]in` and exfiltrates Base64 data every 10 minutes. |

## Offensive Assessment
* **Strengths:** Accounting staff routinely handle invoices, making the lure believable, and linking to an external binary avoids attachment filters during delivery.
* **Weaknesses / OPSEC Risks:** Plain HTTP delivery and cleartext SMTP `AUTH LOGIN` expose the executable, Base64 payloads, and hardcoded mailer credentials in network traffic, while the regular 10-minute interval makes outbound traffic easy to detect.
