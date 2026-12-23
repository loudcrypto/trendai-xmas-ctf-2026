## Door 1: The First Door | Chapter 1: The Alert | [points]
Question: Which workstation raised the alert about a hidden, encoded
PowerShell command? (host name)
Status: solved Time: 18:50-19:34, 19:48-20:00 (56 min)

### What worked
Tool: Observed Attack Techniques
Filters: Severity Critical + High + Medium, Detected Last 30 days
Method: scrolled to the time of the alert, looked for PowerShell detections

### Key evidence
Host: DESKTOP-S0LRJ3V (also shown as DESKTOP-S0LRJ3V.TMLAB.DK, 10.255.99.2)
User: ?
Command line: ?

| Time | Severity | Detection | Technique |
|------|----------|-----------|-----------|
| 13:41:07 (x2) | High | Possible Suspicious Hidden PowerShell Command... | T1059.001, T1132 |
| 13:41:08 | Medium | Powershell Encrypted Command | T1059.001, T1059.003 |

Decoding steps: none needed
Flag: DESKTOP-S0LRJ3V
Screenshots: c1-d01-query.png (full page), c1-d01-answer.png (single row)

### Dead ends

In the first iteration, I used Explorer with Endpoint as the data source and Log Type set to ALL, with a custom period from 2026-11-04 13:41:00 to 14:00. I used only an asterisk (`*`) in the search bar, which matches everything. No luck. Too much data. Too much noise.

### Lesson learned

ques, with Event Severity set to Critical, High and Medium, and Detected set to Last 30 Days. Then I just scrolled down to around 13:43:00 and found a PowerShell-related entry with the hostname.