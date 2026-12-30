# Day 12 · Review and Milestone 2

## Event path (my drawing)
1. Something happens: net user testuser ... /add
2. Windows writes an event: Security log, Event ID 4720
3. The agent reads the channel: WazuhSvc reads the Security channel
4. It sends the event to the manager on port 1514: windows-target (.30) → wazuh-server (.10)
5. A decoder extracts fields: data.win.system.eventID, the user name, etc.
6. Rules match and assign a level: rule 60109 "User account enabled or created", level 8
7. The alert is indexed: stored so it can be searched
8. I see it in the dashboard: Threat Hunting search finds it

## Traced event
- 4720 (user created): rule.id = 60109, rule.description = User account enabled or created
- 4726 (user deleted): rule.id = 60111, rule.description = User account disabled or deleted

## Self-quiz (answered before checking)
1. Decoders read the raw log and pull out its fields. Rules check those fields, match them, and give them a level.
2. 4625 = failed logon. 4720 = a user account was created.
3. Sysmon Event 1 gives the full command line, plus the parent process and file hash. 4688 records that a process started, but the command line is off by default.
4. 1514
5. If an agent shows Disconnected: can I reach the server with a ping (and am I using the right IP, .10)? Is the agent service and wazuh-server running? What does the agent log (ossec.log) say? Is port 1514 blocked by the firewall?
- Score: 5/5

## Stuck story (if anything broke)
- Nothing broke today.

## What confused me
- Nothing. I worked through everything fine.