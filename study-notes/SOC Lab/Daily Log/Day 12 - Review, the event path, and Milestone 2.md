---
date: 2026-12-29
tags: [soc-lab]
---
# Day 12 - Review, the event path, and Milestone 2

## Goal for today
Trace one event all the way from keyboard to the dashboard

## Notes

> [!abstract] The event path (keyboard → dashboard) EXAMPLE
> | # | Step | My example (testuser) |
> |---|---|---|
> | 1 | Something happens | `net user testuser ... /add` |
> | 2 | Windows writes an event | Security log, Event ID `4720` |
> | 3 | The agent reads the channel | WazuhSvc reads the Security channel |
> | 4 | It sends the event to the manager on port `1514` | windows-target (.30) → wazuh-server (.10) |
> | 5 | A **decoder** extracts fields | `data.win.system.eventID`, the user name, etc. |
> | 6 | **Rules** match and assign a level | rule `60109` "User account enabled or created", level 8 |
> | 7 | The alert is indexed | stored so it can be searched |
> | 8 | You see it in the dashboard | Threat Hunting search finds it |



## Screenshots

