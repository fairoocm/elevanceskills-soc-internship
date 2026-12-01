# HawkEye Lab — Purple Team Handover Report

**Lab:** CyberDefenders HawkEye  
**Target Host:** BEIJING-5CD1-PC (10.4.10.132, Windows 7 / NT 6.1)  
**Purpose:** Connect the Red Team attack path and Blue Team forensic findings into practical detection and prevention improvements.

## Summary
The exercise showed how an invoice link on a Windows 7 workstation led to `HawkEye Keylogger Reborn v9` execution and 10-minute SMTP credential exfiltration. While packet analysis captured every step after the fact, preventative and alerting controls did not stop or flag the activity automatically.

## Attack-to-Defense Mapping & Gaps

| Attack Stage | Offensive Action | Observed Telemetry | Gap Identified | Improvement |
| :--- | :--- | :--- | :--- | :--- |
| Initial Access | Invoice lure linking to `proforma-invoices[.]com` | DNS query & HTTP GET request | External links and uncategorized domains were not blocked or rewritten | Add link inspection/rewriting on email gateways and block risky/new domains |
| Execution | Download & run `tkraw_Protected99.exe` over HTTP | HTTP executable response (`application/x-msdownload`), Windows 7 User-Agent | Direct `.exe` downloads were allowed and legacy Windows 7 remained in use | Block `.exe`/executable downloads on proxies where not needed and retire Windows 7 |
| Discovery | External IP check via `bot.whatismyipaddress[.]com` | DNS & HTTP GET to IP-lookup service | No alert when non-browser processes check external IP services | Alert on non-browser processes querying IP-check domains |
| Exfiltration | SMTP `AUTH LOGIN` to `23.229.162.69` every 10 minutes | Outbound SMTP traffic & Base64 mail payloads | Workstations could connect directly to outside SMTP servers | Restrict outbound SMTP at the firewall to approved mail servers and alert on regular outbound intervals |

## Handover Actions
* **Quick Wins:** Block the observed IoCs (`proforma-invoices[.]com`, `217.182.138.150`, `23.229.162.69`), restrict direct outbound SMTP from workstations, and add alerts for executable downloads and periodic outbound connections.
* **Follow-Up Hardening:** Migrate legacy Windows 7 hosts, enable endpoint logging (such as Sysmon and SIEM forwarding) to check host persistence alongside network traffic, and run targeted phishing exercises for finance/accounting staff.
