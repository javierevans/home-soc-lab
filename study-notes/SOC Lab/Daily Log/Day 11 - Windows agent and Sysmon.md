---
date: 2026-12-28
tags: [soc-lab]
---
# Day 11 – Windows agent and Sysmon

## Goal for today
get the windows-target to report to wazuh, including detailed Sysmon events 

## Notes
By default windows commands miss a lot
- which command was types 
- which program started which 
- what network connections a program made 

**Sysmon** (System Monitor: a free Microsoft Sysinternals tool that logs what programs do) fills that gap ( its key events)
- 1 = process created with the full command line and its parent process 
- 3 = network connection
- 11 = File created 
- 13 = Registry value set ( the registry is the windows big settings database )
- 22 = DNS query (Domain Name System: looking up a website's IP address)

Caution:  **Sysmon** Event IDs, in their own channel. Sysmon 1 is not the same as Security 4624.

Sysmon logs only what its **config file** tells it to
-  [SwiftOnSecurity sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config),  keeps useful events and drops noise
- Wazuh agent needs one setting to also collect the Sysmon channel.

```
Image:        C:\Windows\System32\whoami.exe   <- the program that ran
CommandLine:  whoami /all                      <- exactly what was typed
ParentImage:  C:\Windows\System32\cmd.exe      <- what started it
User:         WINDOWS-TARGET\labuser           <- who ran it
Hashes:       SHA256=...                       <- fingerprint of the file
```

> [!abstract] Reading a Sysmon Event 1
> | Field | Example | What it tells you |
> |---|---|---|
> | Image | `C:\Windows\System32\whoami.exe` | The program that ran |
> | CommandLine | `whoami /all` | Exactly what was typed |
> | ParentImage | `C:\Windows\System32\cmd.exe` | What started it |
> | User | `WINDOWS-TARGET\labuser` | Who ran it |
> | Hashes | `SHA256=...` | Fingerprint of the file |
>
> In Wazuh: `data.win.eventdata.image`, `.commandLine`, `.parentImage`

> [!abstract] Day 11 commands (Admin PowerShell inside windows-target)
> | Command | What it does |
> |---|---|
> | `msiexec.exe /i $env:tmp\wazuh-agent WAZUH_MANAGER='192.168.56.10' WAZUH_AGENT_NAME='windows-target'` | Installs the Wazuh agent MSI (`/q` = silent, which hides errors) |
> | `Get-Service Wazuh*` | Lists services starting with Wazuh (PowerShell's `systemctl status`) |
> | `Start-Service WazuhSvc` / `NET START WazuhSvc` | Starts the agent |
> | `Restart-Service WazuhSvc` | Restarts it after a config change |
> | `whoami /groups \| findstr /i "high"` | Am I Admin? Prints "High Mandatory Level" if yes |
> | `Invoke-WebRequest -Uri <url> -OutFile <file>` | Downloads a file (PowerShell's curl/wget) |
> | `Expand-Archive Sysmon.zip -DestinationPath .` | Unzips here (`.` = this folder) |
> | `.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml` | Installs Sysmon with the SwiftOnSecurity config |
> | `notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"` | Opens the agent config (quotes needed because of spaces and `(x86)`) |
> | `cmd /c whoami /all` | Runs whoami through cmd, which triggers a Wazuh alert |
> | `net user` | Lists local accounts (discovery) |

> [!info] Added to ossec.conf (just above </ossec_config>)
> ```xml
> <localfile>
>   <location>Microsoft-Windows-Sysmon/Operational</location>
>   <log_format>eventchannel</log_format>
> </localfile>
> ```

## Screenshots

**Both agents active (proof shot)**
![[day11-agents-active.png]]

**My Sysmon Event 1 alert: whoami /all, started by cmd.exe (rule 92032)**
![[day11-sysmon-whoami.png]]
