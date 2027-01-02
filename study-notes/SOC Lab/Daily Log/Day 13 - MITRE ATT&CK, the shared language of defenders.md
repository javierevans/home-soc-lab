---
date: 2026-12-30
tags: [soc-lab]
---
# Day 13 - MITRE ATT&CK, the shared language of defenders

## Goal for today

Read an ATT&CK ID, name the tactics and have a plan of 8 techniques to test 

## Notes

**MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge, kept by MITRE, a US nonprofit)
- A free catalog of how real attackers behave built for real incidents with 2 main levels 

| **Tactic**    | the attacker's **goal**: the "why". Example: Persistence (keep a way back in).                                                                            |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Technique** | **how** they reach that goal, with an ID like `T1053`. A **sub-technique** is a more specific version: `T1053.005` is Scheduled Task/Job: Scheduled Task. |

> [!abstract] ATT&CK Enterprise tactics (attack order)
> | # | Tactic | ID | The attacker's goal |
> |---|---|---|---|
> | 1 | Reconnaissance | `TA0043` | Scout the target |
> | 2 | Resource Development | `TA0042` | Get tools and infrastructure ready |
> | 3 | Initial Access | `TA0001` | Get in |
> | 4 | Execution | `TA0002` | Run their code |
> | 5 | Persistence | `TA0003` | Keep a way back in |
> | 6 | Privilege Escalation | `TA0004` | Get admin/SYSTEM rights |
> | 7 | Stealth | `TA0005` | Blend in and hide |
> | 8 | Defense Impairment | `TA0112` | Break defenses (clear logs, kill antivirus) |
> | 9 | Credential Access | `TA0006` | Steal passwords |
> | 10 | Discovery | `TA0007` | Look around |
> | 11 | Lateral Movement | `TA0008` | Move to other machines |
> | 12 | Collection | `TA0009` | Gather the data they want |
> | 13 | Command and Control | `TA0011` | Talk to their own server |
> | 14 | Exfiltration | `TA0010` | Take the data out |
> | 15 | Impact | `TA0040` | Do damage (ransomware, wipe, disrupt) |
>
> 7 + 8 used to be one tactic: **Defense Evasion**. Wazuh may still use that name.

> [!example] Decoding an ATT&CK ID
> ```
> T1136.001
> T1136  = Create Account     <- the technique
>  .001  = Local Account      <- the sub-technique
> tactic = Persistence        <- why: the attacker makes their own
>                                account so they can get back in later
> ```


> [!abstract] My 8 techniques
> | ID | Technique (parent) | Sub-technique | Tactic | Detection |
> |---|---|---|---|---|
> | `T1136.001` | Create Account | Local Account | Persistence | Security `4720` (account created), right after `net.exe` or `powershell.exe` runs. Wazuh rule `60109` |
> | `T1053.005` | Scheduled Task/Job | Scheduled Task | Execution, Persistence, Privilege Escalation | Sysmon `1`: `schtasks.exe /create`, especially tasks that run as SYSTEM |
> | `T1059.001` | Command and Scripting Interpreter | PowerShell | Execution | Sysmon `1`: `powershell.exe` with `-EncodedCommand` / `-enc` in the command line |
> | `T1547.001` | Boot or Logon Autostart Execution | Registry Run Keys / Startup Folder | Persistence, Privilege Escalation | Sysmon `13` (registry value set) under `...\CurrentVersion\Run` |
> | `T1003.001` | OS Credential Dumping | LSASS Memory | Credential Access | An odd process opens `lsass.exe` and then writes a dump file (Sysmon `10` process access + `11` file created) |
> | `T1087.001` | Account Discovery | Local Account | Discovery | Sysmon `1`: `net user`, `net localgroup`, `whoami` (your Day 11 alert, rule `92032`) |
> | `T1082` | System Information Discovery | none | Discovery | Sysmon `1`: `systeminfo.exe`, `hostname` |
> | `T1685.005` | Disable or Modify Tools | Clear Windows Event Logs | Defense Impairment | Security `1102` (audit log cleared). Very loud and easy to catch |


## Screenshots

