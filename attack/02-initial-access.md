# Phase 2: Initial Access — RDP Brute Force

## Objective
Gain initial access to the Windows host using the RDP service identified during reconnaissance.

## Technique
**Brute Force: Password Guessing** — [T1110.001](https://attack.mitre.org/techniques/T1110/001/)\
**Remote Services: Remote Desktop Protocol** — [T1021.001](https://attack.mitre.org/techniques/T1021/001/)\
**Tactics:** Credential Access, Lateral Movement / Initial Access

## What I Did

### 1. Built a custom wordlist
Rather than using a generic/public wordlist, I used an AI tool to generate a list of plausible passwords tailored to the lab scenario, to simulate a more realistic, targeted brute-force attempt rather than a blind dictionary attack.

### 2. Brute-forced RDP credentials
Using the wordlist against `192.168.56.20`, I ran the following command:

```bash
hydra -l admin -P rdp_wordlist.txt rdp://192.168.56.20
```
<img width="1920" height="1008" alt="Screenshot 2026-11-11 231415" src="https://github.com/user-attachments/assets/06873e7c-fe36-4e56-ba6b-c21c6f6c8523" />

### 3. Successful login
The brute force returned valid credentials, and I confirmed access by logging in via RDP:


<img width="1920" height="1008" alt="Screenshot 2026-11-11 231704" src="https://github.com/user-attachments/assets/a355a585-ebfc-4d36-88c5-7f5a559f340e" />

## Notes
- This simulates a common real-world scenario: internet- or network-exposed RDP with weak or guessable passwords remains one of the most frequently abused initial access vectors (e.g. in ransomware intrusions).
- A production environment should have RDP restricted to a VPN or jump host, account lockout policies enabled, and MFA on remote access — all of which would have slowed or blocked this attempt.
