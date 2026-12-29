# Detection 02: Account Creation and Privilege Escalation

## 1. Objective

The objective of this investigation was to identify and analyse the creation of unauthorised Windows user accounts and changes to local group memberships using Wazuh.

The investigation focused on determining whether the accounts created during the attack simulation were recorded in Windows Security Event Logs and whether Wazuh generated corresponding alerts.

## 2. Attack Context
During the Red Team simulation, I successfully accessed the compromised Windows machine through Remote Desktop Protocol (RDP).

After gaining access, I first ran the `net user` command to find out the accounts in the windows host.

I then created two local Window accounts:
- `svc_update`
- `sethb`

I subsequently added both accounts to the following local groups:

- Administrators
- Remote Desktop Users

Adding these accounts to privileged groups provided them with additional permissions on the compromised machine.

The Blue Team investigation aimed to identify these account creation and group membership activities using Wazuh.

## 3. Evidence Collected
The investigation focused on collecting Windows Security Events associated with discovery, account creation and local group membership modifications.

### 3.1 Discovery
I used this query to filter for Discovery commands ran on the windows host `agent.name: "WIN-HOST" and rule.mitre.tactic: "Discovery"`

<img width="1919" height="773" alt="Screenshot 2026-12-23 230607" src="https://github.com/user-attachments/assets/d926e7c5-8b0e-46e3-baa4-b2f95e2be2ca" />

I then expanded the first log and saw the `net user` command I ran after gaining access.

<img width="479" height="365" alt="discovery" src="https://github.com/user-attachments/assets/12dccadd-487f-4661-bf02-d52fa617089d" />

### 3.2 User Account Creation
