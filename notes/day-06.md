# Day 6 · Logs: where they live and how to read them

## What I did
- Made failed SSH logins on purpose from my PC (as admin, labuser and john), then searched ubuntu-target's logs to find them and count them by IP address. 
  Result: 7 failed logins, all from 192.168.56.1 (my PC).

## What I learned
- auth.log holds authentication messages (logins and sudo). syslog holds most other system messages.
- A log is a time-stamped record of something that happened. It answers: who, what, when, from where, and did it work.
- grep searches for a specific phrase, in quotes: grep "Failed password" /var/log/auth.log
- The pipe, part by part:
  - grep: keep only the failed-login lines
  - awk '{print $(NF-3)}': print the 4th word from the end of each line, which is the IP
  - sort: put identical IPs next to each other
  - uniq -c: show each IP once, with a count of how many times it appeared (works because sort put them together)
  - sort -rn: biggest count first (-r = reverse, -n = numbers)
- "Failed password for labuser" = a real account, wrong password.
  "Failed password for invalid user admin/john" = the account doesn't even exist, a sign someone is guessing usernames.

## What confused me
- awk, and why the pipe kept giving extra results. Two problems:
  1. grep said "binary file matches" and printed nothing. Fix: grep -a (treat it as text).
  2. sudo logs every command I run, so my own grep commands showed up as "Failed password" matches. Fix: | grep -v sudo (keep only lines that don't mention sudo).