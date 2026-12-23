## Door 1: The First Door | Chapter 1: The Alert | 10 points

- **Question:** Which workstation raised the alert about a hidden, encoded PowerShell command? (host name)
- **Status:** solved
- **Time:** 18:50-19:34, 19:48-20:00 (56 min)
- **Flag:** DESKTOP-S0LRJ3V

### What worked

The next pivot was to use Observed Attack Techniques, with Event Severity set to Critical, High and Medium, and Detected set to Last 30 Days. Then I just scrolled down to around 13:43:00 and found a PowerShell-related entry with the hostname.

### Key evidence

- **Host:** DESKTOP-S0LRJ3V (also shown as DESKTOP-S0LRJ3V.TMLAB.DK, 10.255.99.2)
- **User:** ?
- **Command line:** ?

| Time | Severity | Detection | Technique |
|------|----------|-----------|-----------|
| 13:41:07 (x2) | High | Possible Suspicious Hidden PowerShell Command... | T1059.001, T1132 |
| 13:41:08 | Medium | Powershell Encrypted Command | T1059.001, T1059.003 |

![Observed Attack Techniques filtered by severity](../screenshots/c1-d01-query.png)

![PowerShell detection on DESKTOP-S0LRJ3V](../screenshots/c1-d01-answer.png)

### Dead ends

In the first iteration, I used Explorer with Endpoint as the data source and Log Type set to ALL, with a custom period from 2026-11-04 13:41:00 to 14:00. I used only an asterisk (`*`) in the search bar, which matches everything. No luck. Too much data. Too much noise.

### Lesson learned

ques, with Event Severity set to Critical, High and Medium, and Detected set to Last 30 Days. Then I just scrolled down to around 13:43:00 and found a PowerShell-related entry with the hostname.
