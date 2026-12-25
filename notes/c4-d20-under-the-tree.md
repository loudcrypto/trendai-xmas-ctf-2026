## Door 20: Under the Tree | Chapter 4: Christmas Eve | 20 points

- **Question:** Which ransomware binary was dropped on TM-AD01? It was never run. (file name)
- **Status:** Solved
- **Time:** 13:25-13:44, 14:44-15:01 (36 min)
- **Flag:** santa_x64.exe

### What worked

I moved to Observed Attack Techniques. I used the severity High and inspected multiple events until I found a custom detection filter that starts with "Detects suspicious powershell process...".

![Observed Attack Techniques event](../screenshots/c4-d20-answer.png)

### Key evidence

- **Logged:** ?
- **Host (`endpointHostName`):** TM-AD01 (192.168.10.110)
- **User (`logonUser`):** Administrator
- **Ran as (`processUser` and `objectUser`):** SYSTEM
- **Script (`processCmd`):** `"powershell" -NoProfile -NonInteractive -Command ...`, which contains `$name = "santa_x64.exe"`
- **Command it ran (`objectCmd`):** `"C:\Windows\System32\vssadmin.exe" list shadows`
- **Started by (`parentCmd`):** `"C:\Program Files\Crucible\crucible-agent.exe" --config "C:\ProgramData\Crucible\agent.json" service`
- **Detections:** "Detects suspicious powershell process starts with base64 encoded c..." (High) and "Listing Volume Shadow Copy via VSSAdmin" (Low)

### Dead ends

The Explorer search failed multiple times. I wasn't sure what I was looking for. I tried to use the MITRE ATT&CK framework to narrow it down, but ended up wasting time.

### Lesson learned

You don't always need Explorer.