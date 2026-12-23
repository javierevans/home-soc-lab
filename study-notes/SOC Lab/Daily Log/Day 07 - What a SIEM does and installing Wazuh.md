---
tags: [soc-lab]
---
# Day 7 – What a SIEM does and installing Wazuh

**Goal:** Wazuh server is up and running and can log into its dashboard from Windows

**SIEM:** Security Information and Event Management
- one system that collects logs from every machine and raises alerts

> [!example] The five parts of a SIEM
> | # | Part | What it does |
> | --- | --- | --- |
> | 1 | **Agent** | a small program on each machine ships its logs to the server |
> | 2 | **Decoder** | pulls fields out of each raw line: user, source IP, program |
> | 3 | **Rules** | test those fields. A match makes an **alert** with a level from 0 to 15 (higher = more serious) |
> | 4 | **Indexer** | stores alerts in a search database |
> | 5 | **Dashboard** | a website where an analyst searches and investigates |
>
> It's yesterday's pipe, automated: the decoder is your `awk`, the rule is your `grep "Failed password"`, and the dashboard is your `sort | uniq -c`, for every machine at once.
>
> **Wazuh** is a free SIEM with all five parts. The all-in-one install puts the **manager** (receives events and runs the rules), the **indexer** and the **dashboard** all on `wazuh-server`. Agents talk to it on port **1514** (events) and **1515** (enrollment: signing up), and you reach the dashboard on **443** (HTTPS (HyperText Transfer Protocol Secure: encrypted web)). Those are three of your seven ports.
