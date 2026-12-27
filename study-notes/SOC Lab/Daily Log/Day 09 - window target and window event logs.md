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









