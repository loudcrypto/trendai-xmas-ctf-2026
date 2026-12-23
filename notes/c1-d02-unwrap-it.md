## Door 2: Unwrap It | Chapter 1: The Alert | 20 points

- **Question:** On DESKTOP-S0LRJ3V, the workstation that raised the alert, decode the command that was pasted into the Run dialog. What does its Write-Host print to the console?
- **Status:** Solved
- **Time:** 21:28-21:40 (12 min)
- **Flag:** ELFCREW-STAGE2

### What worked

I went to Explorer, wrapped the `-enc` value in quotes in the search field (`"-enc"`, Last 30 days) and ran the query. It came back with 4 results. I inspected each one and found the Base64 string.

I then used this in the Mac terminal:

```bash
echo 'VwByAGkAdABlAC0ASABvAHMAdAAgACIARQBMAEYAQwBSAEUAVwAtAFMAVABBAEcARQAyACIAOwAgAFMAdABhAHIAdAAtAFMAbABlAGUAcAAgAC0ATQBpAGwAbABpAHMAZQBjAG8AbgBkAHMAIAA1ADAAMAA=' | base64 -d
```

### Key evidence

- **Event type:** TELEMETRY_PROCESS_CREATE
- **Program (`objectFilePath`):** `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`
- **Options in `objectCmd`:** `-nop -w hidden -enc`
- **Decoded command:** `Write-Host "ELFCREW-STAGE2"; Start-Sleep -Milliseconds 500`

![Explorer query](../screenshots/c1-d02-query.png)

![Process event with the encoded command](../screenshots/c1-d02-evidence.png)

![CyberChef output with null characters](../screenshots/c1-d02-cyberchef.png)

### Dead ends

I used CyberChef to decode it. It came back with a flag, but there were a lot of null characters. I cleaned it up, but the page still wouldn't allow me to submit the flag.

### Lesson learned

CyberChef probably carried the null characters over into the submission box, while using Terminal didn't introduce them.