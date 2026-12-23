---
date: 2026-12-20
tags: [soc-lab]
---
# Day 8

## Goal 
Get an Ubuntu-target to report to Wazuh, and find and read an alert on your own failed logins. 

## Notes
alert - a structured record  that are split into named filed 

SOC -security operations center 

| `agent.name`       | Which machine it came from                                                                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rule.id`          | Which rule fired (**5760** = sshd authentication failed)                                                                                                   |
| `rule.level`       | How serious, 0 to 15                                                                                                                                       |
| `rule.description` | The rule's plain-English summary                                                                                                                           |
| `data.srcip`       | The source IP the decoder pulled out of the log                                                                                                            |
| `rule.mitre.id`    | The MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge: a public catalog of attacker techniques) technique. You'll learn these next week. |
| `full_log`         | The original raw log line                                                                                                                                  |
### alert written in JSON

``` json 
{ 
"agent": { "name": "ubuntu-target", "ip": "192.168.56.20" },
  "rule": {
    "id": "5760",
    "level": 5,
    "description": "sshd: authentication failed.",
    "mitre": { "id": ["T1110.001"], "tactic": ["Credential Access"] }
  },
  "data": { "srcip": "192.168.56.1", "srcuser": "labuser" },
  "full_log": "... sshd[2214]: Failed password for labuser from 192.168.56.1 port 51234 ssh2"
}
```


## Commands / configs
```bash

```





