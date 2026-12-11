# Day 1 · Set up your workbench

## What I did
- Checked virtualization is enabled in Task Manager
- Installed VirtualBox + Extension Pack, VM folder E:\VMs
- Made the host-only lab network 192.168.56.1, DHCP off
- Downloaded Ubuntu Server 24.04.5, Windows 11 Enterprise eval, Kali (VirtualBox) to D:\ISOs
- Made the home-soc-lab repo and cloned it to ~\Projects

## What I learned
- NAT: the VM can reach the internet, but nothing can reach the VM.
- Host-only: a private network between my PC and my VMs only. This is my lab network.
- Bridged: the VM joins my home Wi-Fi like a real device, so I never use it for the lab.

## What confused me
- Network Manager was hidden until I switched VirtualBox to Expert mode.