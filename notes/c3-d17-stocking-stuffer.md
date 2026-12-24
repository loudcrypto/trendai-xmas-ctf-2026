## Door 17: Stocking Stuffer | Chapter 3: The Buyer Moves | 30 points

- **Question:** Which Windows service did the attacker try to create on the application server? (service name)
- **Status:** Solved
- **Time:** 21:07-21:19, 22:07-22:12 (17 min)
- **Flag:** JingleUpdateSvc

### What worked

I used the search term `"DESKTOP-4GE5HC3"`. It resulted in 379 events. Carefully inspecting a few of the logs showed the right answer.

![Explorer query and event](../screenshots/c3-d17-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:48:43 Danish time
- **Host (`endpointHostName`):** DESKTOP-4GE5HC3
- **User (`logonUser`):** ?
- **Command (`objectCmd`):** `"sc.exe" create JingleUpdateSvc binPath= "cmd.exe /c exit 0 & rem 0314b10d-e787-47d0-9f2a-bc8d4f34f7da" start= demand DisplayName= JingleUpdateSvc`

### Dead ends

The first time, I used Explorer in a broad way, and there was too much noise. I tried Observed Attack Techniques and found nothing. Then I revisited the 16th challenge and kind of decided to review all the logs from the machine DESKTOP-4GE5HC3. That helped.

### Lesson learned

Revisit previous challenges. They might have hints or clues.