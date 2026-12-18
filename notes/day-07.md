# Day 7 · What a SIEM does, and installing Wazuh

## What I did
- Installed the Wazuh SIEM (version 4.14, all-in-one) on wazuh-server.
- Checked that wazuh-manager was active (running) and that its ports were listening: 1514, 1515 and 443.
- Logged in to the Wazuh dashboard from Windows at https://192.168.56.10.
- Took a wazuh-installed snapshot.

## What I learned (one line each)
- Agent: the program on each machine that sends its logs to the Wazuh server.
- Decoder: pulls fields out of each log line, like user and source IP.
- Rule: a test on those fields. If it matches, it makes an alert.
- Alert level: how severe an alert is, 0 to 15. Higher = more serious.
- Indexer: the database that stores the alerts so we can search them.

## What confused me
- Remembering that systemctl status shows whether a service is running. That's why I checked wazuh-manager.
- Then I checked the ports, because a service being on doesn't mean it's listening on the right ports.
- Re-learning how to look the Wazuh password back up (the tar command).