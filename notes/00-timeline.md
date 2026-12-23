# Incident timeline

**Incident window:** 4 Nov 2026, 12:50-14:00 Danish time (11:50-13:00 UTC)
**Console time zone:** Danish time (UTC+1), because 13:41 fits the window
**All times below are in:** Danish time (UTC+1)

## Events (in order of attacker activity)
| Time | Host | User | What happened | Source | Sure? |
|------|------|------|---------------|--------|-------|
| ? | DESKTOP-S0LRJ3V | TMLAB\Administrator | Opened julebonus_2026.html from Downloads in Edge | Door 3, Explorer | Yes |
| 13:41:07 | DESKTOP-S0LRJ3V | ? | Hidden PowerShell command, pasted into the Run dialog (2 detections) | Doors 1 and 2, Observed Attack Techniques, Explorer | Yes |
| 13:41:08 | DESKTOP-S0LRJ3V | ? | Encoded PowerShell command detected | Door 1, Observed Attack Techniques | Yes |

## Things to search for again
| Type | Value | First seen in | Searched everywhere? |
|------|-------|---------------|----------------------|
| Host | DESKTOP-S0LRJ3V | Door 1 | No |
| IP | 10.255.99.2 (same host) | Door 1 | No |
| IP | 192.168.10.236 (same host) | Door 3 | No |
| Text | ELFCREW-STAGE2 | Door 2 | No |
| File | julebonus_2026.html | Door 3 | No |

## Answered
- **What did the hidden command do?** Printed "ELFCREW-STAGE2", then waited half a second (Door 2)
- **What started it?** The user pasted it into the Run dialog (Door 2), as told by julebonus_2026.html (Door 3)

## Open questions
- Which user ran the PowerShell command?
- How did the attacker get in?