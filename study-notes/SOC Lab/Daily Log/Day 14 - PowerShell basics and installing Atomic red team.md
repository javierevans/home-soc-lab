---
date: 2027-01-01
tags: [soc-lab]
---
# Day 14 - PowerShell basics and installing Atomic red team

## Goal for today

Install Atomic Red Team on windows-target and be able to list the test for any technique 
## Notes

**PowerShell** - Windows powerful shell. 
- Its command are called **cmdlets** and are named **Verb-Noun** 
	- Examples include `Get-Process` or `Get-LocalUser`.  `Get-Service`, `Invoke-WebRequest`, `Restart-Service`
- Its pipe `|` passes whole objects instead of text 
	- On Linux, `awk '{print $3}'` cuts text by position
	- In PowerShell you just ask for a property by name, like `Sort-Object CPU`

**Atomic Red Team** - Is a free library of small, scripted tests ("atomics"), each one acting out a single ATT&CK technique.
- `Invoke-AtomicRedTeam` is the PowerShell tool that runs them. Every test has a **cleanup** command to undo it.

> [!abstract] My 8 techniques
> | ID | Technique (parent) | Sub-technique | Tactic | Detection | Test # | GUID |
> |---|---|---|---|---|---|---|
> | `T1136.001` | Create Account | Local Account | Persistence | Security `4720` right after `net.exe` / `powershell.exe`. Wazuh rule `60109` | 4 | `6657864e-0323-4206-9344-ac9cd7265a4f` |
> | `T1053.005` | Scheduled Task/Job | Scheduled Task | Execution, Persistence, Privilege Escalation | Sysmon `1`: `schtasks.exe /create`, especially tasks that run as SYSTEM | 2 | `42f53695-ad4a-4546-abb6-7d837f644a71` |
> | `T1059.001` | Command and Scripting Interpreter | PowerShell | Execution | Sysmon `1`: `powershell.exe` with `-EncodedCommand` / `-e` | 17 | `a538de64-1c74-46ed-aa60-b995ed302598` |
> | `T1547.001` | Boot or Logon Autostart Execution | Registry Run Keys / Startup Folder | Persistence, Privilege Escalation | Sysmon `13` under `...\CurrentVersion\Run` | 1 | `e55be3fd-3521-4610-9d1a-e210e42dcf05` |
> | `T1003.001` | OS Credential Dumping | LSASS Memory | Credential Access | An odd process opens `lsass.exe`, then writes a dump file (Sysmon `10` + `11`) | 2 | `2536dee2-12fb-459a-8c37-971844fa73be` |
> | `T1087.001` | Account Discovery | Local Account | Discovery | Sysmon `1`: `net user`, `net localgroup`, `whoami` (Day 11 rule `92032`) | 8 | `80887bec-5a9b-4efc-a81d-f83eb2eb32ab` |
> | `T1082` | System Information Discovery | none | Discovery | Sysmon `1`: `systeminfo.exe`, `hostname` | 1 | `66703791-c902-4560-8770-42b8a91f7667` |
> | `T1685.005` | Disable or Modify Tools | Clear Windows Event Logs | Defense Impairment | Security `1102` (audit log cleared) | 1 | `e6abb60e-26b8-41da-8aae-0c35174b0967` |


## Screenshots

**Wazuh noticed the Atomic Red Team install: rule 92203 "Executable file created by powershell" (level 6)**
![[day14-atomic-install-alerts.png]]
