---
date: 2026-12-27
tags: [soc-lab]
---
# Day 09  – window target and window event log 

## Goal for today
Create  a Windom VM on the lab network and find logon and account events in the logs 

## Notes
**Linux logs** - are kept as text files in `/var/log`
**window logs** - are kept inside the event log 
- The one defenders live in is security 

> [!abstract] Windows Event IDs to know by heart
> | Event ID | What it means | Why it matters |
> |---|---|---|
> | `4624` | Successful logon | Someone got in |
> | `4625` | Failed logon | Wrong password, like Linux's "Failed password" |
> | `4672` | Logon with admin-level privileges | An admin just logged on |
> | `4688` | New process created | A program was started (needs an audit setting turned on) |
> | `4720` | User account created | Attackers make backdoor accounts |
> | `4732` | User added to a local group | Like being added to Administrators |
> | `1102` | Security log was cleared | Someone wiping evidence |
>
> **The attack story:** failed logons (`4625`) until one works (`4624`), then a new account (`4720`) added to Administrators (`4732`), and finally the attacker wipes the evidence (`1102`).


> [!abstract] Logon events aka Logon Type (how someone logged in)
> | Type | What it means |
> |---|---|
> | `Type 2` | at the keyboard (interactive) | 
> | `Type 3`| over the network (like a file share) | 
> | `Type 10` | Remote Desktop (RDP (Remote Desktop Protocol, port 3389)) |  

> [!abstract] Day 9 commands (Windows, run in Admin PowerShell)
> | Command | What it does |
> |---|---|
> | `Get-NetAdapter` | Lists network cards. "Ethernet" = NAT (Adapter 1), "Ethernet 2" = host-only (Adapter 2) |
> | `ipconfig` | Shows each adapter's IP. 169.254.x.x = no DHCP answered |
> | `New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.56.30 -PrefixLength 24` | Gives host-only the fixed IP .30 (24 = /24) |
> | `New-NetFirewallRule -DisplayName "Lab allow ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow` | Lets pings in (Windows blocks them by default) |
> | `ping -n 3 192.168.56.20` | Windows ping: `-n` = count (Linux uses `-c`) |
> | `net user testuser Lab-Passw0rd! /add` | Creates a user → Event 4720 |
> | `runas /user:testuser cmd` | Runs cmd as testuser. Wrong password → Event 4625 |
> | `net user testuser /delete` | Deletes the test user (cleanup) |
> | `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 3 \| Format-List TimeCreated, Message` | Pulls the 3 newest failed logons |
> | `& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" snapshot "windows-target" take "clean-install"` | Snapshot from PowerShell on my PC |
>
> **Pattern:** Windows commands are Verb-Noun. `Get-` reads, `New-` creates, `Set-` changes. Admin PowerShell = Windows' sudo.
> 
> [!info] Setting the IP and ping rule (my output)
> ```
> PS C:\WINDOWS\system32> New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 192.168.56.30 -PrefixLength 24
> IPAddress      : 192.168.56.30
> InterfaceAlias : Ethernet 2
> PrefixLength   : 24
> PrefixOrigin   : Manual
> AddressState   : Tentative   ← becomes Preferred a few seconds later
>
> PS C:\WINDOWS\system32> New-NetFirewallRule -DisplayName "Lab allow ping" ...
> DisplayName   : Lab allow ping
> Enabled       : True
> Direction     : Inbound
> Action        : Allow
> PrimaryStatus : OK
> ```
> **Gotchas:** without Admin PowerShell → "Access is denied". Typo `New-NetIPAdrdress` → "not recognized".


> [!tip] Reading Windows Security logs
> ```
> PS> Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 3 | Format-List TimeCreated, Message
>
> TimeCreated : 12/26/2026 10:20:15 PM
> Message     : An account failed to log on.
>               Logon Type:        2
>               Account For Which Logon Failed:
>                   Account Name:  testuser
>               Failure Information:
>                   Failure Reason: Unknown user name or bad password.
> ```
> Swap `Id=4625` for `4720` to see account creations ("A user account was created", with the new Account Name).
> **What to read first:** Account Name (who), Logon Type (how), Failure Reason (why).
> 





