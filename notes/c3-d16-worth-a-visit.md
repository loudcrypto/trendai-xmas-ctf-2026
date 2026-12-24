## Door 16: Worth a Visit | Chapter 3: The Buyer Moves | 20 points

- **Question:** Which host and TCP port did the attacker test from the finance PC? (HOST:PORT)
- **Status:** Solved
- **Time:** 20:29-20:32 (3 min)
- **Flag:** DESKTOP-4GE5HC3:3389

### What worked

I used Explorer with Data source / processor set to Endpoint and the search term `"Test-NetConnection"`. It resulted in 3 events.

![Explorer query and event](../screenshots/c3-d16-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:47:23 Danish time
- **Host (`endpointHostName`):** DESKTOP-S0LRJ3V
- **User (`logonUser`):** Administrator
- **Command (`processCmd`):** `"powershell.exe" -NoProfile -Command "Test-NetConnection -ComputerName DESKTOP-4GE5HC3 -Port 3389 | Out-Null"`

### Dead ends

None.

### Lesson learned

None.