---
tags: [soc-lab]
---
# Day 6 – Logs: where they live and how to read them

**Goal:** find failed logins in a Linux log and count them by IP address

**log**
- a time-stamped record of something that happened

For a defender, logs answer five questions:

> [!example] Five questions
> | Who | What | When | From where | Did it work? |
> | --- | --- | --- | --- | --- |
> | which account | what they did | the timestamp | which IP | success or fail |

On Ubuntu, three places matter today:

|                     |                                                                                                                                              |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `/var/log/auth.log` | logins and sudo (auth = authentication: proving who you are)                                                                                 |
| `/var/log/syslog`   | most other system messages                                                                                                                   |
| `journalctl`        | a command that reads the systemd journal<br>• systemd: the program that starts and runs services, which keeps its own log called the journal |

> [!example] One auth.log line taken apart
> Here is one `auth.log` line taken apart. Ubuntu 24.04 writes the date in ISO (International Organization for Standardization: the year-month-day format) style; older systems write `Dec 21 14:02:11`.
>
> | Part | Field |
> | --- | --- |
> | `2026-12-21T14:02:11.482913-05:00` | WHEN |
> | `ubuntu-target` | HOST |
> | `sshd[2214]:` | PROGRAM |
> | `Failed password` | WHAT |
> | `for invalid user admin` | WHO |
> | `from 192.168.56.1` | FROM WHERE |
> | `port 51234 ssh2` | DETAILS |
>
> **"invalid user"** means the account doesn't exist. Someone trying usernames that don't exist is a classic sign of password guessing.
>
> The Linux trick that makes logs useful is the **pipe** `|`. It sends one command's output into the next command, so small tools combine into a big one. Think of an assembly line: each tool does one job and passes the result down.

> [!example] The pipe, step by step
> | Command | What it does |
> | --- | --- |
> | `grep "Failed password" ...` | keep failed-login lines |
> | `grep -v sudo` | drop sudo's own log lines (your earlier searches), -v = keep lines that don't match |
> | `awk '{print $(NF-3)}'` | print the 4th word from the end. The line ends *IP port 51234 ssh2*, so that's the IP. (NF = number of fields) |
> | `sort` | put identical IPs next to each other |
> | `uniq -c` | collapse repeats and count them (uniq = unique) |
> | `sort -rn` | biggest count first (-r = reverse, -n = as numbers) |
>
> Every failure came from `192.168.56.1`: your PC. In a real attack you'd see a stranger's IP with hundreds of tries. That's exactly what Kali will produce in Week 3.
