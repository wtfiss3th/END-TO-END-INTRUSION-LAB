# Phase 5: Establishing Persistence

## Objective
Establish persistence on the compromised Windows machine to maintain access beyond the initial payload execution. Two Windows persistence mechanisms were demonstrated: scheduled task persistence and registry run key persistence.

## Techniques
- Scheduled Task/Job: Scheduled Task - [T1053.005](https://attack.mitre.org/techniques/T1053/005/)
- Boot or Logon Autostart Execution: Registry Run Keys / Startup Folder - [T1547.001](https://attack.mitre.org/techniques/T1547/001/)

**Tactics:** Persistence

## What I did
After successfully establishing a Meterpreter session on the compromised Windows host, I attempted to configure persistence using two different Windows mechanisms.

### 1. Scheduled Task Persistence (Unsuccessful Attempt)
I initially attempted to establish persistence using Windows Task Scheduler by creating a scheduled task named `Adobe Acrobat Update Task`.
The task was intended to execute the previously delivered `WindowsUpdateHelper.exe` payload whenever a user logged into the machine.

**Command Executed:**

```cmd
schtasks /create /tn "Adobe Acrobat Update Task" /tr "C:\Users\Public\WindowsUpdateHelper.exe" /sc onlogon /ru admin
```

<img width="1587" height="200" alt="Screenshot 2026-12-28 223613" src="https://github.com/user-attachments/assets/459234b1-8984-4911-aa64-3daf11c113e0" />


**Why I Chose the Name "Adobe Acrobat Update Task"**

I chose this name to make the scheduled task resemble a legitimate software update task. Adobe Acrobat is widely recognised software, so using its name could make the task appear less suspicious during casual inspection of Windows Task Scheduler.

The intention was to demonstrate how attackers may use misleading task names to disguise unauthorised activity as routine software maintenance.

**Note:** The scheduled task creation ultimately failed, so this naming strategy was only part of the attempted technique.

### 2. Registry Run Key Persistence (Successful)

After the scheduled task attempt failed, I proceeded with an alternative persistence mechanism using the Windows Registry.
I configured a Registry Run Key under the current user's registry hive.

**Command Executed:**

```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Run" /v "WindowsUpdate" /t REG_SZ /d "C:\Users\Public\WindowsUpdateHelper.exe" /f
```
<img width="1860" height="68" alt="image" src="https://github.com/user-attachments/assets/78a64fc5-789b-4481-b452-b1da9fdb939a" />



**Result:**\
The Registry modification completed successfully.
The Run Key was configured to launch the referenced executable when the associated user logged into Windows.
Unlike the scheduled task attempt, this persistence mechanism was successfully configured.

## Notes
- Windows Task Scheduler can be abused to establish persistence through scheduled execution.
- Registry Run Keys can be abused to automatically launch unauthorised executables during user logon.
- Misleading task and registry value names can make suspicious entries less obvious during manual inspection.
- Executables running from unusual locations such as `C:\Users\Public\` should be investigated.
- Monitoring changes to scheduled tasks and sensitive Registry locations is important for endpoint security.

