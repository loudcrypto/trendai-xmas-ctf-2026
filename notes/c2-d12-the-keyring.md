## Door 12: The Keyring | Chapter 2: For Sale | 30 points

- **Question:** On DESKTOP-S0LRJ3V, which file did the attacker try to save the SAM hive to? (file name)
- **Status:** Solved
- **Time:** 11:50-11:53 (3 min)
- **Flag:** sam-backup-69d9cd38-6939-4a.hiv

### What worked

I used Explorer with Data source / processor set to Endpoint. The search term `"SAM"` returned 6 events. The first one was the right one.

![Explorer query](../screenshots/c2-d12-query.png)

### Key evidence

- **Logged:** 2026-11-04 13:41:27 Danish time
- **Host (`endpointHostName`):** DESKTOP-S0LRJ3V
- **User (`logonUser`):** Administrator
- **Command (`objectCmd`):** `"reg.exe" save HKLM\SAM C:\Windows\SystemTemp\sam-backup-69d9cd38-6939-4a.hiv /y`

![File name in objectCmd](../screenshots/c2-d12-answer.png)

### Dead ends

None.

### Lesson learned

None.