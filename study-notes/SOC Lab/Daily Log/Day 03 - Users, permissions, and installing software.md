---
tags: [soc-lab]
---
# Day 3 – Users, Permissions, and installing software

**Goal:**
- read permission strings
- change permissions
- create users
- install packages

Linux is multi-user. Every file has an owner, a group (a named set of users who share access) and permission for three audiences.

| ==“Audiences”== | ==“Permissions”== |
| --- | --- |
| **user** (the owner) | **r** (read) |
| **group** | **w** (write) |
| **other** (everyone else) | **x** (execute, or enter for a folder) |

> [!example] Permission string → number
> | type | owner | group | others | |
> | --- | --- | --- | --- | --- |
> | `-` | `rw-` | `r--` | `---` | **= 640** |
> | `-` file, `d` folder | 4+2+0 = **6** | 4+0+0 = **4** | 0+0+0 = **0** | |

## How to read permission strings

1. First character is file type
2. Put rest into groups of three
    - owner → **xxx** xxx xxx
    - group → xxx **xxx** xxx
    - others → xxx xxx **xxx**

As numbers:
- r = 4
- w = 2
- x = 1
- `-` = 0
- add up per group

> [!example] Common ones
> Read `-rw-r-----` like this: the first character is the file type, then three groups of three: owner `rw-`, group `r--`, others `---`. As numbers, r = 4, w = 2, x = 1, added up per group, so `rw-r-----` is **640**. Common ones:
>
> | Number | String | Meaning |
> | --- | --- | --- |
> | **644** | `rw-r--r--` | Owner edits, everyone reads. Normal files. |
> | **755** | `rwxr-xr-x` | Owner does everything, everyone else can run or enter. Programs and folders. |
> | **600** | `rw-------` | Only the owner, nobody else. Private things like SSH keys. |

## root

- all-powerful admin account
- you don't log in to root, you put `sudo` in front of one command to run it as root
    - ▲ sudo = “super user do”: run this one command as root

> [!warning] Attackers love bad permissions
> - a password file anyone can read
> - a script that anyone can edit that root runs

Software comes from **packages** (bundles of a program plus everything it needs)

**apt** downloads and installs them from Ubuntu's servers (Advanced Package Tool: Ubuntu's app store for the command line)

> [!example] Reading `ls -l`: /etc/passwd and /etc/shadow
> | type | owner | group | others | links | owner | group | file |
> | --- | --- | --- | --- | --- | --- | --- | --- |
> | `-` | `rw-` | `r--` | `r--` | 1 | root | root | /etc/passwd |
> | `-` | `rw-` | `r--` | `---` | 1 | root | shadow | /etc/shadow |
>
> - /etc/passwd = **644**: owner reads and writes, group reads, others read
> - /etc/shadow = **640**: owner reads and writes, the shadow group reads, others get nothing (it holds password hashes)
>
> **Key**
> - type: `-` = file, `d` = folder · links: how many names point to the file (ignore for now)
> - r = read (4) · w = write (2) · x = execute (1) · `-` = no. The order is always r w x.
> - Add each set of three: `rw-` = 4+2+0 = 6 · `r--` = 4 · `---` = 0
> - The left side is what each audience can do. The right side is who owns the file.
