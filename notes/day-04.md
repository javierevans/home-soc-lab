# Day 4 · Networking basics and a fixed IP address

## What I did
- Gave ubuntu-target a static (permanent) IP address, 192.168.56.20, with netplan
- Logged into the server from Windows PowerShell over SSH with labuser's password

## What I learned
- Every device on a network has its own IP address
- /24 at the end is the subnet: a group of addresses that can talk to each other directly.
  The first three numbers are the network, the fourth is the device
- A device runs many services, each listening on a numbered port.
  The IP is the street address, the port is the apartment number
- Ports: 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS, 3389 RDP, 1514/1515 Wazuh
- TCP sets up a connection first and checks the data arrives. UDP just sends (DNS, most of the time)
- Ping uses ICMP (Internet Control Message Protocol) to ask "are you there?"
- nano is a text editor inside the shell, since servers don't have Notepad
- Netplan is Ubuntu's network configuration system. Settings go in a YAML file in /etc/netplan:
  network → version 2 → ethernets → enp0s8 → dhcp4: false + addresses: [192.168.56.20/24]

## What confused me
- What the other lines in the netplan file did. They're an outline: network settings →
  wired cards → enp0s8 → don't use DHCP, use this fixed address
- I still need to memorize all 7 ports