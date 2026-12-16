# Day 5 · Review, a second server, and Milestone 1

## What I did
- Created a second VM, wazuh-server (6 GB RAM, 2 CPUs, 50 GB disk), installed Ubuntu Server on it, and gave it the fixed IP 192.168.56.10 with netplan.
- Made sure it communicates: wazuh-server and ubuntu-target can ping each other.
- Fixed the disk: Ubuntu's installer only used about half of the 50 GB (the main drive was 23.45 GB). I used lvextend to grow it to about 48 GB. The other ~2 GB is the /boot section.

## Self-quiz: about 5.75 / 6
1. Got it: /var/log holds the logs, /etc holds the configuration.
2. Got it: 640 means the owner can read and write, the group can only read, and others get nothing.
3–4. Got them.
5. Half right: 22 = SSH, 53 = DNS. I remembered HTTP (port 80) but forgot 443 is HTTPS, the encrypted version.
6. Got it: check from the bottom up.

## What confused me
- Remembering the netplan YAML from memory: network → version → ethernets → enp0s8 → dhcp4: false → addresses. I need to get that memorized.