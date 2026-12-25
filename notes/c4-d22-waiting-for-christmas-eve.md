## Door 22: Waiting for Christmas Eve | Chapter 4: Christmas Eve | 30 points

- **Question:** Which file did the attacker hide in the machine keys folder on DESKTOP-S0LRJ3V? It was never run. (file name)
- **Status:** Solved
- **Time:** 15:29-15:31 (2 min)
- **Flag:** 7a1c9e44d8f3b2a6e0c5d9f1a3b7c2e8_krampus

### What worked

I used the keyword `"Keys"` in the Explorer search. It resulted in 2 events.

![Explorer query and event](../screenshots/c4-d22-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:49:22 Danish time
- **Host (`endpointHostName`):** DESKTOP-S0LRJ3V
- **User (`logonUser`):** Administrator
- **Ran as (`objectUser`):** SYSTEM
- **Event type (`eventSubId`):** 101 - TELEMETRY_FILE_CREATE
- **File (`objectFilePath`):** `C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\7a1c9e44d8f3b2a6e0c5d9f1a3b7c2e8_krampus`
- **Created by (`processCmd`):** `"C:\Program Files\TemperAgent\temper-agent.exe" run`

### Dead ends

None.

### Lesson learned

None.