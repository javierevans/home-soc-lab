# Day 11 · Windows agent and Sysmon

## What I did
- Connected the Wazuh server to windows-target with a Wazuh agent, then added Sysmon so I can look deeper into the logs: what commands were typed and what programs were run.

## What I found
- Sysmon Event 1 for whoami /all (rule 92032):
  - image = C:\Windows\System32\whoami.exe
  - commandLine = whoami /all
  - parentImage = C:\Windows\System32\cmd.exe

## Why the parent process is useful
- It shows what started a program. whoami started by cmd that I opened is normal, but the same command started by Word or a browser would be a sign of an attack.

## What I learned
- Sysmon IDs: 1 process, 3 network, 11 file, 13 registry, 22 DNS

## What confused me
- Connecting how things run on Linux with how they run on Windows, so I can be proficient in both.