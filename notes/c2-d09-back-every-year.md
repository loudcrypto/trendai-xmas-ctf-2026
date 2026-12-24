## Door 9: Back Every Year | Chapter 2: For Sale | ? points

- **Question:** What is the name of the scheduled task that runs the second stage at every logon?
- **Status:** solved
- **Time:** 09:22-09:24 (2 min)
- **Flag:** NorthPoleSync

### What worked

I used Explorer with the data source set to All and the search term `"Scheduled"`. It returned a lot of data (58 events). However, the telltale sign was the PowerShell process.

![Explorer query and event](../screenshots/c2-d09-query.png)

### Key evidence

- **Logged:** 2026-11-04 13:36:16 Danish time (from the screenshot)
- **Host (`endpointHostName`):** TM-AD01
- **IP (`endpointIp`):** 192.168.10.110
- **User (`logonUser`):** Administrator
- **Started by (`parentCmd`):** `"C:\Program Files\TemperAgent\temper-agent.exe" run` (from the screenshot)
- **Command (`processCmd`):**

```powershell
"powershell.exe" -NoProfile -Command "Get-ScheduledTask -TaskName 'NorthPoleSync','TemperLab*' -ErrorAction SilentlyContinue | ForEach-Object { $_.TaskName }"
```

### Dead ends

None.

### Lesson learned

The challenge mentions the Finance PC. However, it looks like I pulled the flag from the Active Directory server.