# A SOC Analyst Investigation Lab

**Disclaimer:** This project was conducted entirely in an isolated home lab (VirtualBox host-only network) for educational purposes. No real systems, networks, or data were accessed. All IP addresses are private-range lab addresses.

## OVERVIEW
This project simulates a full intrusion against a Windows host — from external reconnaissance through RDP brute forcing, persistence, and data exfiltration — and documents the subsequent detection and investigation of that intrusion using Wazuh (SIEM) and Sysmon.

The goal was to practice both sides of the same incident: carrying out a realistic attack chain, and then investigating it as a SOC analyst would, using host and SIEM telemetry to reconstruct what happened, validate what the logs could and couldn't prove, and identify detection gaps.

## Lab Environment

| Role | OS | IP Address | Notes |
|------|----|-----------|-------|
| Attacker | Kali Linux | 192.168.56.11 | nmap, Metasploit/msfvenom, Python HTTP server |
| Victim | Windows 10/11 | 192.168.56.20 | Sysmon installed, Wazuh agent registered |
| SIEM | Wazuh Manager | 192.168.56.40 | Wazuh indexer + dashboard |

* **Network:** VirtualBox Host-Only Adapter, `192.168.56.0/24`, static IPs
* **Log sources:** Windows Security event log, Sysmon (`Microsoft-Windows-Sysmon/Operational`), forwarded to Wazuh via the Wazuh agent

## Tools Used

* nmap (network/service discovery)
* Hydra (RDP brute force) with an AI-generated wordlist
* msfvenom / Metasploit Framework (payload generation and handler)
* Python 3 `http.server` (payload delivery)
* Sysmon (process, registry, file, and network telemetry)
* Wazuh 4.x (log aggregation, alerting, DQL-based threat hunting)

## Attack Chain

<img width="5280" height="620" alt="attack chain" src="https://github.com/user-attachments/assets/7659a1ee-c39f-472f-8d8c-a79425974019" />

## Summary: Attack Stages Mapped to MITRE ATT&CK

| # | Stage | Action Taken | Technique | MITRE ID | Tactic |
|---|-------|--------------|-----------|----------|--------|
| 1 | Reconnaissance | Scanned 192.168.56.0/24 with nmap to enumerate live hosts and services | Network Service Scanning | [T1046](https://attack.mitre.org/techniques/T1046/) | Discovery |
| 2 | Initial Access | Brute-forced RDP credentials using a custom AI-generated wordlist | Brute Force: Password Guessing | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Credential Access |
| 3 | Initial Access | Logged in successfully via RDP | Remote Services: RDP | [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Lateral Movement / Initial Access |
| 4 | Persistence / Priv Esc | Created local accounts `svc_update` and `sethb` | Create Account: Local Account | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) | Persistence |
| 5 | Persistence / Priv Esc | Added both accounts to local Administrators and Remote Desktop Users groups | Account Manipulation | [T1098](https://attack.mitre.org/techniques/T1098/) | Persistence / Privilege Escalation |
| 6 | Resource Development | Built `WindowsUpdateHelper.exe` payload with msfvenom | Develop Capabilities: Malware | [T1587.001](https://attack.mitre.org/techniques/T1587/001/) | Resource Development |
| 7 | Delivery / Execution | Served payload via Python HTTP server, downloaded and executed on victim | Ingress Tool Transfer | [T1105](https://attack.mitre.org/techniques/T1105/) | Command and Control |
| 8 | Execution | Payload spawned an elevated `cmd.exe` shell | Command and Scripting Interpreter | [T1059.003](https://attack.mitre.org/techniques/T1059/003/) | Execution |
| 9 | Persistence | Created a disguised scheduled task (`Adobe Acrobat Update Task`) to relaunch the payload on logon | Scheduled Task/Job | [T1053.005](https://attack.mitre.org/techniques/T1053/005/) | Persistence |
| 10 | Persistence | Added a Run key (`HKCU...\Run\WindowsUpdate`) to relaunch the payload on logon | Boot or Logon Autostart Execution: Registry Run Keys | [T1547.001](https://attack.mitre.org/techniques/T1547/001/) | Persistence |
| 11 | Collection | Staged a fake confidential file (`finance.xlsx`) in `C:\Users\Public` | Data from Local System | [T1005](https://attack.mitre.org/techniques/T1005/) | Collection |
| 12 | Exfiltration | Downloaded the file to the attacker machine via the Meterpreter session | Exfiltration Over C2 Channel | [T1041](https://attack.mitre.org/techniques/T1041/) | Exfiltration |
