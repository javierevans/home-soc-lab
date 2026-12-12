# Day 2 · Build a Linux server and learn the shell

## What I did

- Created the ubuntu-target VM in VirtualBox: Ubuntu 24.04 LTS (64-bit), 2 GB RAM, 2 CPUs, 25 GB disk in E:\VMs
- Gave it two network cards: Adapter 1 = NAT (internet for downloads), Adapter 2 = Host-only (lab network). Had to power the VM off first to add Adapter 2
- Re-attached the Ubuntu ISO when the VM said "No bootable medium found"
- Installed Ubuntu Server: hostname ubuntu-target, user labuser, OpenSSH server on, no snaps
- Saw enp0s3 get 10.0.2.15 from NAT, while enp0s8 (host-only) got no address because DHCP is off. I'll set it to 192.168.56.20 on Day 4
- Logged in and practiced the shell: pwd, ls -la, cd, mkdir, echo with > and >>, cat, cp, mv, rm, man
- Created, copied, renamed and deleted files and folders from the command line

## What I learned
- Servers usually have no desktop. You drive them through the shell (the command line).
- Every command has the same shape: command -options arguments
  e.g. ls -l /etc → ls = the command (list), -l = option (long format), /etc = argument (which folder)
- Linux keeps everything in one file tree that starts at / (called "root"). No C: or D: drives.
- The folders that matter most for security:
  - /etc      → configuration files for the system and services
  - /var/log  → log files, the evidence of what happened
  - /home     → each user's personal folder (mine is /home/labuser)
  - /usr/bin  → the programs I run (ls, cat, cp live here)
- / (root of the tree) is NOT the same as /root (the admin user's home folder).
- Absolute path starts at / (/var/log/auth.log). Relative path starts from where I am (notes/day-02.md). ~ = my home folder.
- > writes to a file and wipes what was there. >> adds to the end and keeps what was there.
- Core commands: pwd, ls -la, cd, mkdir, echo, cat, cp, mv, rm (no recycle bin!), man
- 5 files in /var/log: 
- 3 files in /etc:  

## What confused me

- Some of the VM configuration settings in VirtualBox: where Settings lives,
  why the VM had to be powered off before adding Adapter 2, and why the ISO
  had to be re-attached after powering off.
- How I fixed it: power off first, then Settings > Network > Adapter 2;
  remount the ISO from the "No bootable medium" dialog.
