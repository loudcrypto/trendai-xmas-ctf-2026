# Incident timeline

**Incident window:** 4 Nov 2026, 12:50-14:00 Danish time (11:50-13:00 UTC)
**Console time zone:** Danish time (UTC+1), because 13:41 fits the window
**All times below are in:** Danish time (UTC+1)

## Events (in order of attacker activity)
| Time | Host | User | What happened | Source | Sure? |
|------|------|------|---------------|--------|-------|
| 13:41:07 | DESKTOP-S0LRJ3V | ? | Hidden PowerShell command (2 detections) | Observed Attack Techniques | Yes |
| 13:41:08 | DESKTOP-S0LRJ3V | ? | Encoded PowerShell command detected | Observed Attack Techniques | Yes |

## Things to search for again
| Type | Value | First seen in | Searched everywhere? |
|------|-------|---------------|----------------------|
| Host | DESKTOP-S0LRJ3V | Door 1 | No |
| IP | 10.255.99.2 (same host) | Door 1 | No |

## Open questions
- Which user ran the PowerShell command?
- What did the hidden command do?
- What started it?
- How did the attacker get in?