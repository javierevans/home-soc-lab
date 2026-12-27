# Day 9: windows-target and Windows event logs

## What I did
- Created the windows-target VM (Windows 11 Enterprise eval, saved in C:\VMs because E: is almost full).
- Set it up with a local account (Sign-in options → Domain join instead), skipped updates, installed Guest Additions.
- Gave it a static IP: `New-NetIPAddress` → 192.168.56.30 on "Ethernet 2" (host-only).
- Added a firewall rule to allow pings, then pinged it from the lab.
- Made a test user, failed a login on purpose with `runas`, deleted the user, then read the events with `Get-WinEvent`.

## What I found
- 4720: account created = testuser
- 4625: failed logon for testuser, Logon Type = (from my event)

## What I learned
- The Event ID tells you what kind of event it is. The Logon Type tells you how someone logged on (2 keyboard, 3 network, 10 RDP).
- Windows blocks pings by default, so you need a firewall rule. Ubuntu Server doesn't block them.
- When the NAT cable is unplugged, Ubuntu waits about 2 minutes at boot for a network that won't answer. Slow boot = isolated.
- Admin PowerShell is Windows' version of sudo. Without it, `New-NetIPAddress` says "Access is denied".
- Linux vs Windows: `ping -c 3` on Linux is `ping -n 3` on Windows.

## What confused me
- Nothing. I need to practice the snapshot commands, `Get-WinEvent`, and the small differences between Linux and Windows commands.