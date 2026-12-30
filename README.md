# home-soc-lab

```mermaid
flowchart LR
  subgraph lab["Host-only network 192.168.56.0/24"]
    wz["wazuh-server<br>Wazuh SIEM<br>.10"]
    ut["ubuntu-target<br>.20"]
    wt["windows-target + Sysmon<br>.30"]
  end
  pc["My PC<br>VirtualBox host, .1"] -->|SSH, dashboard on 443| wz
  ut -->|Wazuh agent, 1514/1515| wz
  wt -->|Wazuh agent, 1514/1515| wz
```

Home SOC lab notes: Wazuh, Sysmon, Suricata

## Lab safety

- Every VM is on a VirtualBox host-only network (192.168.56.0/24). Nothing is bridged to my home network.
- The NAT adapter is only for downloads, and it is disconnected (Cable Connected unticked) before any attack, malware capture, or replay.
- I take a snapshot before every attack so I can roll back.
- Malware traffic captures are opened only inside lab VMs.
- I only attack machines I built, inside this lab.
- No real passwords or personal information are stored in this repo.

## Week 2: Wazuh

**What I installed:** Wazuh 4.14 (all-in-one SIEM) on wazuh-server, Wazuh agents on ubuntu-target and windows-target, and Sysmon with the SwiftOnSecurity config on windows-target. Wazuh now catches failed SSH logins on Linux, and on Windows it shows new user accounts and the exact commands that ran, plus what started them.

**Screenshot:** a Sysmon alert in Wazuh for `whoami /all`, showing the command line and the parent process (cmd.exe).

![Sysmon alert for whoami /all](screenshots/day11-sysmon-whoami.png)

**One thing that went wrong and how I fixed it:** The Windows agent wouldn't start ("service name is invalid", then "Access is denied"). My PowerShell window wasn't actually running as Administrator, so the silent installer failed without showing an error. I re-ran the installer without `/q` so I could see it, then opened a real Administrator window (the title bar says "Administrator:") and started the service. Now I check the title bar first.

## Proof

| Screenshot | What it proves |
|---|---|
| ![Wazuh dashboard login](screenshots/day07-wazuh-dashboard-login.png) | Wazuh 4.14 is installed and its dashboard runs on wazuh-server |
| ![First Wazuh alert](screenshots/day08-first-alert.png) | Wazuh caught my failed SSH logins on ubuntu-target (rule 5760) |
| ![Both agents active](screenshots/day11-agents-active.png) | ubuntu-target and windows-target both report to Wazuh |

## Related project

[secplus-study](https://github.com/javierevans/secplus-study): my CompTIA Security+ (SY0-701) notes and labs. Lab write-ups here end with a "Security+ objectives covered" line that points to the matching notes there.
