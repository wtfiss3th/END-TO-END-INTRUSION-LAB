# Phase 1: Reconnaissance

## Objective
Identify live hosts and running services on the target subnet before attempting any access.

## Technique
**Network Service Scanning** — [T1046](https://attack.mitre.org/techniques/T1046/)
**Tactic:** Discovery

## What I Did
From the attacker machine (`192.168.56.11`), I ran an nmap scan against the lab's host-only subnet to enumerate live hosts and open services:

```bash
nmap -sS -sV  192.168.56.0/24
```

- `-sS` — SYN scan
- `-sV` — service/version detection

## Result

<img width="1920" height="1008" alt="Screenshot 2026-11-09 233322" src="https://github.com/user-attachments/assets/d573627a-13d8-411b-89b9-566061c9774a" />

The scan identified the Windows host at `192.168.56.20` with the following ports open:

| Port |state | Service | Version |
|---|---|---|---|
|135|open|msrpc|Microsoft Windows RPC
|139|open|netbios-ssn|Microsoft Windows netbios-ssn
|445|open|microsoft-ds?|
|3389|open|ms-wbt-server| Microsoft Terminal Services
|5357|open|http|Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)

RDP being open and reachable on `192.168.56.20` was the key finding from this scan. I researched the `ms-wbt-server` service name and found it corresponds to RDP (Microsoft Terminal Services), which confirmed what the port was used for and made it the target for the next phase (initial access via RDP brute force).

## Notes
- This scan was run from within the isolated lab network; no external or production hosts were touched.
- `ms-wbt-server` exposed to the network is itself a finding worth flagging in a real assessment — RDP shouldn't normally be reachable from outside a trusted management network.
