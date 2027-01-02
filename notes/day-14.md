# Day 14 · PowerShell basics and Atomic Red Team

## Verb-Noun
- PowerShell commands (cmdlets) are named Verb-Noun: the verb is the action, the noun is the thing. Examples: Get-Process, Get-LocalUser.
- This is something I need to keep working on.

## What IEX (IWR ...) does
- IWR (Invoke-WebRequest) downloads an outside script, and IEX (Invoke-Expression) runs it straight from memory without saving it to disk. Real malware does this.
- Did Wazuh notice the install? Yes. Defender blocked the first IEX (IWR) try. After that, Wazuh fired rule 92203 "Executable file created by powershell" (level 6) for the files the installer wrote.

## My test numbers
| ID | Windows test # |
|---|---|
| T1136.001 | 4 |
| T1053.005 | 2 |
| T1059.001 | 17 |
| T1547.001 | 1 |
| T1003.001 | 2 |
| T1087.001 | 8 |
| T1082 | 1 |
| T1685.005 | 1 |

## What confused me
- Nothing really. I need a better understanding of Verb-Noun, and of connecting pipelines together more efficiently and quickly.