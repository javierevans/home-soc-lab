# Day 8: First Wazuh agent (ubuntu-target)

## What I did
1. Started wazuh-server (.10) and ubuntu-target (.20).
2. SSH'd into ubuntu-target from PowerShell.
3. Used the Wazuh dashboard wizard to create an agent (Linux DEB amd64, server address 192.168.56.10, name ubuntu-target).
4. Ran the install commands on ubuntu-target, then `systemctl daemon-reload` and `systemctl enable --now wazuh-agent` (start it now AND every time the system boots). Checked it with `systemctl status`: active (running), version 4.14.11.
5. Unplugged ubuntu-target's NAT adapter (unchecked Virtual Cable Connected) so it's off the internet. It still talks to Wazuh over host-only.
6. Did 3 failed logins with the wrong password and 3 with a user that doesn't exist. Found them in Wazuh with `agent.name: ubuntu-target and rule.id: 5760` and read the alert.
7. Saved a proof shot: screenshots/day08-first-alert.png

## Reading an alert
- **rule.id**: which Wazuh rule fired. 5760 = "sshd: authentication failed".
- **rule.level**: how serious it is, 0 to 15. This one was 5.
- **rule.description**: plain-English summary of what happened.
- **rule.mitre.id**: the MITRE ATT&CK technique it matches. T1110.001 = Password Guessing.
- **data.srcip**: who tried to get in (192.168.56.1, my PC).
- **data.dstuser**: which account they tried (labuser).
- **full_log**: the raw log line, the same "Failed password" line I grepped by hand on Day 6.

## What I learned
Once the servers are set up on the VMs, we disconnect them from the internet unless we're installing something. Wazuh does what I did by hand on Day 6 (grep auth.log) automatically, and tags it with a rule, a level and an attack technique.

## Problems I hit
- Typed `tar -0` (zero) instead of `-O` (capital O), and ran it on ubuntu-target. The password file lives on wazuh-server (.10).
- VirtualBox paused wazuh-server with VERR_DISK_FULL: my E: drive ran out of space. Freed 30 GB, then resumed the VM.
- My Downloads folder isn't in C:\Users\me\Downloads, so `mv` couldn't find the screenshot. Used `explorer .` and dragged it instead.

## What confused me
Going over what each field means so I can read an alert quickly.