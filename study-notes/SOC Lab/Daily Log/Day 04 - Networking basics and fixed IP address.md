---
tags: [soc-lab]
---
# Day 4 – Networking basics and fixed IP address

**Goal:** ubuntu-target has the fixed address `192.168.56.20` and you can SSH into it from Windows

**SSH:** Secure Shell: an encrypted remote command line

Every device on a network has an **IP address**
- Internet Protocol address: the device's number on the network (like a street address)
- `192.168.56.20`

The **/24** after an address
- the subnet = a group of addresses that can talk to each other directly

The first three numbers name the network and the last names the device.

> [!example] 192.168.56.20/24
> | `192.168.56` | `.20` | `/24` |
> | --- | --- | --- |
> | **network** | **device** | **subnet size** |
> | the first 24 bits: same for every lab machine | which machine | .1 to .254 all on one network |

A device runs many services, each listening on a numbered **port**. The address finds the machine, the port finds the service.
- Think apartment building: the IP is the street address, the port is the apartment number

> [!example] Ports
> | Port | Service | What it is |
> | --- | --- | --- |
> | **22** | SSH | remote shell |
> | **53** | DNS | (Domain Name System) turns names into IPs |
> | **80** | HTTP | (HyperText Transfer Protocol) web |
> | **443** | HTTPS | web, encrypted (S = Secure) |
> | **3389** | RDP | (Remote Desktop Protocol) Windows remote desktop |
> | **1514** | Wazuh | agents send events (Tuesday) |
> | **1515** | Wazuh | agents sign up (Tuesday) |

**TCP** (Transmission Control Protocol)
- sets up a connection first and checks that data arrives (SSH, web)

**UDP** (User Datagram Protocol)
- just sends (DNS, most of the time)

**ping** uses **ICMP** (Internet Control Message Protocol: network “status messages”)
- to ask “are you there”

**Nano:** is a simple text editor that runs inside the shell
- servers have no Notepad, so this is how you'll edit config files

**Netplan:** Ubuntu's network configuration system
- you describe what you want in a YAML file in `/etc/netplan` and `netplan apply` makes it happen
