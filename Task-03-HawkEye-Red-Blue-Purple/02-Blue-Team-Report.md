# HawkEye Lab — Blue Team Investigation Report

**Lab:** CyberDefenders HawkEye  
**Affected Host:** BEIJING-5CD1-PC (10.4.10.132, Windows 7 / NT 6.1)  
**Tools Used:** Wireshark, CyberChef, VirusTotal, WHOIS / IP lookup  
**Objective:** Reconstruct the intrusion from the packet capture, identify indicators of compromise (IoCs), and outline response steps.

## Summary
Analysis of the packet capture (`4,003` packets, duration `01:03:41`, starting `2019-04-10 20:37:07 UTC`) shows that internal host `BEIJING-5CD1-PC` (`10.4.10.132`) downloaded and ran `HawkEye Keylogger Reborn v9` (`tkraw_Protected99.exe`) after connecting to an invoice-themed domain. Once active, the malware checked the external IP and exfiltrated Base64-encoded credential data over SMTP every 10 minutes.

## Timeline & Key Findings

| Stage | Findings & Artifacts |
| :--- | :--- |
| Host Profiling | Endpoints and DHCP Option 12 identify `BEIJING-5CD1-PC` (`10.4.10.132`, MAC `00:08:02:1c:47:ae`) alongside internal DNS server `10.4.10.4`. |
| Initial Access & Payload | DNS and HTTP traffic show a request to `proforma-invoices[.]com` (`217.182.138.150`) and download of `/proforma/tkraw_Protected99.exe` (`MD5: 71826ba081e303866ce2a2534491a2f7`) from a LiteSpeed server on Windows 7 (`NT 6.1`). |
| External IP Check | The workstation queries `bot.whatismyipaddress[.]com` and exposes public IP `173.66.146.112`. |
| SMTP Exfiltration | Outbound SMTP connections to `23.229.162.69` (Exim 4.91) occur at roughly 10-minute intervals (`20:38:16`, `20:48:20`, and `20:58:24` UTC). |
| Base64 Decoding | Decoding SMTP traffic in CyberChef reveals authentication for `sales.del@macwinlogistics[.]in`, the `HawkEye Keylogger Reborn v9` identifier, and account/credential data tied to Bank of America, AOL, and `roman.mcguire@pizzajukebox[.]com`. |

## Indicators of Compromise (IoCs)
* **Internal Host:** `BEIJING-5CD1-PC` (`10.4.10.132`, MAC `00:08:02:1c:47:ae`)
* **External IP (Victim):** `173.66.146.112`
* **Malicious Domain & IP:** `proforma-invoices[.]com` (`217.182.138.150`)
* **Malware File:** `tkraw_Protected99.exe` (`MD5: 71826ba081e303866ce2a2534491a2f7`)
* **SMTP Exfiltration Server:** `23.229.162.69` (Exim 4.91)
* **Exfiltration Account:** `sales.del@macwinlogistics[.]in`

## Response & Remediation
* **Contain:** Isolate `10.4.10.132` from the network to stop ongoing outbound SMTP transfers.
* **Block:** Block `proforma-invoices[.]com`, `217.182.138.150`, and `23.229.162.69` on firewalls, DNS, and web/mail filters.
* **Eradicate & Recover:** Reimage the Windows 7 system onto a supported OS, reset passwords and MFA across affected accounts (corporate email, AOL, and Bank of America), and review user training around invoice links.
