# Day 13 · MITRE ATT&CK

## Tactic vs technique
- Tactic = the attacker's goal, the "why". Example: Persistence = keep a way back in.
- Technique = how they reach that goal. A sub-technique is a more specific version of the technique.
- Example: tactic Stealth = the attacker's goal is to blend in and hide.

## My 8 techniques
| ID | Tactic | One detection idea |
|---|---|---|
| T1136.001 | Persistence | Security 4720 (account created) right after net.exe or powershell.exe. Wazuh rule 60109 |
| T1053.005 | Execution, Persistence, Privilege Escalation | Sysmon 1: schtasks.exe /create, especially tasks that run as SYSTEM |
| T1059.001 | Execution | Sysmon 1: powershell.exe with -EncodedCommand / -enc |
| T1547.001 | Persistence, Privilege Escalation | Sysmon 13: registry value set under ...\CurrentVersion\Run |
| T1003.001 | Credential Access | An odd process opens lsass.exe, then writes a dump file (Sysmon 10 + 11) |
| T1087.001 | Discovery | Sysmon 1: net user, net localgroup, whoami (Day 11 rule 92032) |
| T1082 | Discovery | Sysmon 1: systeminfo.exe, hostname |
| T1685.005 (was T1070.001) | Defense Impairment | Security 1102 (audit log cleared) |

## Tactics from memory
- I got about 10 of 15

## What confused me
- I need to go through the tactics and techniques more until I know all of them, and learn how to use Atomic Red Team.