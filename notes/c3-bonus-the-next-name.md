## Bonus 3: The Next Name | Chapter 3: The Buyer Moves | 20 points

- **Question:** Which privileged account did the buyer look up from the application server? (account name)
- **Status:** Solved
- **Time:** 22:30-22:32 (2 min)
- **Flag:** adm.nikolaj

### What worked

I reused the same search term from the 14th challenge, `"/domain"`. It resulted in 6 events.

![Explorer query and event](../screenshots/c3-bonus-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:48:51 Danish time
- **Host (`endpointHostName`):** DESKTOP-4GE5HC3 (192.168.10.33)
- **User (`logonUser`):** Administrator
- **Ran as (`objectUser`):** SYSTEM
- **Command (`processCmd`):** `"net.exe" user adm.nikolaj /domain`
- **Started by (`parentCmd`):** `"C:\Program Files\TemperAgent\temper-agent.exe" run`

### Dead ends

None.

### Lesson learned

None.