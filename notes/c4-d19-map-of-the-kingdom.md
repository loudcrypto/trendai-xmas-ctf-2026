## Door 19: Map of the Kingdom | Chapter 4: Christmas Eve | 20 points

- **Question:** Which script mapped the domain's controllers and trusts on TM-AD01? (file name)
- **Status:** solved
- **Time:** 13:12-13:15 (3 min)
- **Flag:** naughty_or_nice.bat

### What worked

I reused the search term `"/domain"`. It resulted in 6 events. I found the first entry and the flag.

![Explorer query and event](../screenshots/c4-d19-answer.png)

### Key evidence

- **Logged:** 2026-11-04 12:50:02 Danish time
- **Host (`endpointHostName`):** TM-AD01 (192.168.10.110)
- **User (`logonUser`):** Administrator
- **Ran as (`objectUser`):** SYSTEM
- **Script (`processCmd`):** `"cmd.exe" /c C:\ProgramData\TmLab\naughty_or_nice.bat`
- **Command it ran (`objectCmd`):** `nltest /domain_trusts`
- **Started by (`parentCmd`):** `"C:\Program Files\TemperAgent\temper-agent.exe" run`
- **Second run:** 2026-11-04 13:49:10 Danish time, same host, script and command (seen in the Bonus 3 screenshot)

### Dead ends

None.

### Lesson learned

None.