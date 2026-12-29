# Detection 01: Initial Access - RDP Brute-Force Activity

## 1. Objective
The objective of this investigation was to identify and analyse suspicious Remote Desktop Protocol (RDP) authentication attempts against the Windows endpoint using Wazuh.

The investigation focused on identifying repeated failed authentication attempts followed by a successful login, which could indicate a brute-force attack.

## 2. Attack Context

During the Red Team simulation, I performed a simulated RDP brute-force attack against the Windows target machine using a custom wordlist.

The attack resulted in a successful RDP login, providing initial access to the target Windows machine.

The Blue Team investigation aimed to determine whether these authentication activities were recorded and detected by Wazuh.

## 3. Evidence Collected

The following evidence was collected from the Wazuh dashboard:

### 3.1 Failed Authentication Attempts
I used this query to filter for the failed logon attempts ` data.win.system.eventID: "4625"`

<img width="1915" height="883" alt="Screenshot 2026-12-23 223824" src="https://github.com/user-attachments/assets/0e036a92-2ad1-4355-9c3f-79ffa5090c4e" />

- Based on the above screenshot, it was clear that there was numerous attempts to login via RDP.
- I then exapanded several of the logs to see whether the attempt was coming from one IP, and indeed found that the attempts were coming from the attackers machine with IP `192.168.56.11` targeted to the windows host with IP `192.168.56.20` as shown below.
  
<img width="480" height="361" alt="intial access" src="https://github.com/user-attachments/assets/bd5aa712-e078-464b-9ffe-44186d4cc6ed" />

### 3.2 Successful Authentication 
I used this query to filter for the successful logon attempts ` data.win.system.eventID: "4624"`

<img width="1915" height="175" alt="Screenshot 2026-12-23 224803" src="https://github.com/user-attachments/assets/bc3eaf00-0e92-4ce2-8c86-69c730b51a00" />

Based on the above screenshot, it was clear that the attackers managed to gain access after multiple failed logon attempts.

## 4. Recommended SOC Response

If the activity is confirmed to be unauthorised, a SOC analyst should:

- Investigate the source IP address.
- Verify whether the successful login was authorised.
- Review the affected account's subsequent activity.
- Check for suspicious account creation and privilege changes.
- Escalate the incident according to the organisation's incident response procedures.

## 5. MITRE ATT&CK Mapping

| Technique ID | Technique | Description |
|---|---|---|
| T1110.001 | Password Guessing | Attempting authentication using multiple passwords |
| T1021.001 | Remote Desktop Protocol | Using RDP to access a remote Windows system |

**Tactic:** Credential Access and Lateral Movement.

## Conclusion

This investigation demonstrates how Windows authentication logs collected through Wazuh can be used to investigate suspicious RDP activity.

By correlating failed and successful authentication events, a SOC analyst can establish a timeline of authentication activity and identify potentially unauthorised access.

The final conclusion should be based on the actual Wazuh alerts and Windows event records collected during the simulation.
