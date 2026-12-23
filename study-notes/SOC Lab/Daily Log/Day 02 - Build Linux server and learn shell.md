---
date: 11/12/26
tags: [soc-lab]
---
# Day 2 – Build Linux server and learn shell

**Goal:** install an Ubuntu server VM and move its files around from the command line

- most security tools run on Linux
- servers have no desktop
    - servers are driven by the command line
- every command has the same shape
    - ==command -options arguments==

| `ls` | `-l` | `/etc` |
| --- | --- | --- |
| **command** | **option** | **argument** |
| list files | long format: show owner, size, date | which folder to list |

Linux files live in one tree that starts at `/` (No C: or D: drives)

- ==`/etc`==: config files for system and services
- ==`/var/log`==: log files: the evidence of what happened
- ==`/home`==: each user's personal folder
    - `/home/labuser`
- ==`/usr/bin`==: the program you run
    - `ls`, `cat` and friends live here

**Absolute path** starts at `/` (`/var/log/auth.log`)
**Relative path** starts from where you are (`notes/day-01.md`)
`~` means your home folder

**Ubuntu:** a Linux server with no desktop, just a text shell
- servers run this way because it's lighter and has less attacks

**OpenSSH server:** the program that lets you into your machine from another one over SSH
- Secure Shell: an encrypted remote command line

**Snaps:** pre-packaged apps from Canonical
- install only what you need to keep server small

## Command line commands

> [!info] Linux shell commands
> Day 2 · Build a Linux server and learn the shell · run inside ubuntu-target
> *Winter Break Security Lab — Week 1: Foundations*
>
> `command -options arguments` e.g. `ls -l /etc` → list, in long format, the /etc folder

- **Command:** The program you run. Always the first word.
- **Option:** Changes *how* it runs. Starts with `-`. Stackable: `-l -a` = `-la`
- **Argument:** *What* it acts on: a folder, file or text. None given = the folder you're in.
- **Redirection:** `>` and `>>` send output into a file instead of the screen.

| # | Full line | Command | Option(s) | Argument(s) | What it does |
| --- | --- | --- | --- | --- | --- |
| 1 | `pwd` | `pwd` print working directory | none | none | Shows where you are → /home/labuser |
| 2 | `ls -la` | `ls` list | `-l` long format (owner, size, date), `-a` all (shows hidden . files) | none, so: current folder | Lists everything here, in detail |
| 3 | `cd /var/log` | `cd` change directory | none | `/var/log` absolute path | Moves into the log folder |
| 4 | `ls` | `ls` list | none | none | Short list of what's here |
| 5 | `cd ~` | `cd` | none | `~` your home folder | Takes you back home |
| 6 | `mkdir practice` | `mkdir` make directory | none | `practice` new folder's name | Creates a folder |
| 7 | `cd practice` | `cd` | none | `practice` relative path | Moves into practice |
| 8 | `echo "hello lab" > first.txt` | `echo` repeat text back | none | `"hello lab"` quotes keep 2 words as 1 | Writes text into first.txt (**wipes** it first) |
| 9 | `echo "line two" >> first.txt` | `echo` | none | `"line two"` | **Adds** a line to the end |
| 10 | `cat first.txt` | `cat` concatenate | none | `first.txt` | Prints the file on screen |
| 11 | `cp first.txt copy.txt` | `cp` copy | none | `first.txt` source, `copy.txt` destination | Makes a copy |
| 12 | `mv copy.txt renamed.txt` | `mv` move | none | `copy.txt` old name, `renamed.txt` new name | Renames (or moves) a file |
| 13 | `rm renamed.txt` | `rm` remove | none | `renamed.txt` | Deletes it. **No recycle bin!** |
| 14 | `man ls` | `man` manual | none | `ls` which manual | Opens the help page. Press q to quit |

> [!tip] `>` vs `>>` (redirection, not options)
> `>` creates the file, or **wipes** it and starts over.
> `>>` **adds** to the end and keeps what's there.
> They belong to the shell, not to echo. You'll use them to save log searches in Week 2.
