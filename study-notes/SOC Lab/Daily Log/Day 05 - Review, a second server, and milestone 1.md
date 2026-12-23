---
tags: [soc-lab]
---
# Day 5 – Review, a second server, and milestone 1

**Goal:** catch up, build the second server, and prove your two VMs can talk privately

Real labs fail on small things:
- A typo in YAML
    - YAML Ain't Markup Language: the indentation-based setting format netplan uses
- The wrong adapter
- Forgotten sudo

**Troubleshoot:** check one layer at a time, from the bottom up, and don't skip a layer just because you know it's fine

## Why bottom up

- each layer needs the one under it
- if the VM has no address (layer 2), ping (layer 3) can't work, and starting at the ping won't tell you why
- find the lowest layer that is broken and fix that first

## wazuh-server

- Heart of the SOC
    - Security Operations Center: the team and tools that watch for attacks
