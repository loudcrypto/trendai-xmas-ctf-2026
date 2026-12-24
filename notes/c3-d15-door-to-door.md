## Door 15: Door to Door | Chapter 3: The Buyer Moves | 20 points

- **Question:** Which network did the buyer's ping loop walk through? (first three octets, e.g. 10.1.2)
- **Status:** Solved
- **Time:** 20:03-20:05 (2 min)
- **Flag:** 192.168.50

### What worked

I used Explorer with Data source / processor set to Endpoint and the search term `"ping"`. It resulted in 2 events.

![Explorer query and event](../screenshots/c3-d15-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:47:08 Danish time
- **Host (`endpointHostName`):** DESKTOP-S0LRJ3V
- **User (`logonUser`):** Administrator
- **Command (`objectCmd`):** `"cmd.exe" /c "for /L %i in (1,1,20) do @ping -n 1 -w 100 192.168.50.%i"`

### Dead ends

None.

### Lesson learned

None.