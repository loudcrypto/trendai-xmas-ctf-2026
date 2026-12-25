# Incident timeline

**Incident window:** 4 Nov 2026, 12:50-14:00 Danish time (11:50-13:00 UTC)
**Console time zone:** Danish time (UTC+1), because 13:41 fits the window
**All times below are in:** Danish time (UTC+1)

## Events (in order of attacker activity)
| Time | Host | User | What happened | Source | Sure? |
|------|------|------|---------------|--------|-------|
| 12:50:02 | TM-AD01 | SYSTEM | naughty_or_nice.bat ran nltest to list the domain's trusts (earlier run, before the gateway events) | Door 19, Explorer | Yes |
| ? | ns01-tmlab | ? | NetScaler gateway exploited via CVE-2026-88771 | Door 6, Threat Intelligence | No |
| 13:00:36 | ns01-tmlab | - (session 0) | POST request to /logon/LogonPoint/custom/receiver.min.css from 92.118.204.229, with a Base64 string in the User-Agent | Bonus 1, Third-Party Logs | Yes |
| 13:00:43 | ns01-tmlab | nsroot (uid=0) | curl downloaded main.py from 23.27.143.20:9000, saved it as /var/tmp/.m.py and ran it with python3 | Door 11 and Bonus 2, Third-Party Logs | Yes |
| 13:00:45 | ns01-tmlab | uid=0 | Wrote /var/netscaler/logon/LogonPoint/custom/.ctxs.receiver, with receiver.min.css as an alias for it | Door 11, Third-Party Logs | Yes |
| 13:00:48 | ns01-tmlab | ? | Added "php_engine on" to /etc/httpd.conf and reloaded the web server | Door 11, Third-Party Logs | Yes |
| 13:05:51 | ns01-tmlab | j.nissen | GET request to /vpn/index.html from 92.118.204.229 (session 10041) | Bonus 1, Third-Party Logs | Yes |
| ? | ns01-tmlab | j.nissen | VPN session from 92.118.204.229 uploaded the lure file to the Finance share | Doors 4 and 5, Third-Party Logs | No |
| ? | DESKTOP-S0LRJ3V | TMLAB\Administrator | Opened julebonus_2026.html from Downloads in Edge | Door 3, Explorer | Yes |
| 13:41:07 | DESKTOP-S0LRJ3V | ? | Hidden PowerShell command, pasted into the Run dialog (2 detections) | Doors 1 and 2, Observed Attack Techniques, Explorer | Yes |
| 13:41:08 | DESKTOP-S0LRJ3V | ? | Encoded PowerShell command detected | Door 1, Observed Attack Techniques | Yes |
| 13:41:14 | DESKTOP-S0LRJ3V | Administrator | bitsadmin started the job ElfcrewSync to download elfcrew_stage2.dat from temper | Door 7, Explorer | Yes |
| 13:41 | DESKTOP-S0LRJ3V | ? | elfcrew_stage2.dat saved, listing the access as LOT-1224, already sold | Door 8, Response Management | Yes |
| ? | DESKTOP-S0LRJ3V | ? | Scheduled task NorthPoleSync set to run the second stage at every logon | Door 9, question only | No |
| 13:41:20 | DESKTOP-S0LRJ3V | Administrator | msiexec started a silent install of SleighUpdate.msi from temper | Door 10, Explorer | Yes |
| 13:41:21 | DESKTOP-S0LRJ3V | Administrator | msiexec connected to 192.168.50.88 on port 443 | Door 10, Explorer | Yes |
| 13:41:27 | DESKTOP-S0LRJ3V | Administrator | reg.exe tried to save the SAM hive to C:\Windows\SystemTemp\sam-backup-69d9cd38-6939-4a.hiv | Door 12, Explorer | Yes |
| 13:41:27 | DESKTOP-S0LRJ3V | ? | Server & Workload Protection detected the SAM command as malware behaviour (result: Terminated) | Door 12, Explorer | Yes |
| 13:44:35 | ? | ? | Alert "[Threat Hunting] BITSAdmin Job Execution" created, later closed as a false positive | Door 13, Workbench | Yes |
| 13:47:01 | DESKTOP-S0LRJ3V | Administrator | net.exe looked up the domain account svc_rudolph | Door 14, Explorer | Yes |
| 13:47:08 | DESKTOP-S0LRJ3V | Administrator | cmd.exe ran a ping loop over 192.168.50.1 to 192.168.50.20 | Door 15, Explorer | Yes |
| 13:47:23 | DESKTOP-S0LRJ3V | Administrator | PowerShell tested whether DESKTOP-4GE5HC3 answers on port 3389 (RDP) | Door 16, Explorer | Yes |
| 13:48:43 | DESKTOP-4GE5HC3 | ? | sc.exe tried to create the service JingleUpdateSvc | Door 17, Explorer | Yes |
| 13:48:51 | DESKTOP-4GE5HC3 | SYSTEM | net.exe looked up the domain account adm.nikolaj | Bonus 3, Explorer | Yes |
| 13:48:55 | DESKTOP-4GE5HC3 | SYSTEM | rclone.exe started, with a command to copy data to https://temper/api/lab-sink/upload | Door 18, Explorer | Yes |
| 13:49:10 | TM-AD01 | SYSTEM | naughty_or_nice.bat ran nltest to list the domain's trusts | Door 19 and Bonus 3, Explorer | Yes |
| ? | TM-AD01 | SYSTEM | PowerShell script dropped the ransomware file santa_x64.exe, which was never run | Door 20, Observed Attack Techniques | No |
| 13:49:22 | DESKTOP-S0LRJ3V | SYSTEM | temper-agent.exe created 7a1c9e44d8f3b2a6e0c5d9f1a3b7c2e8_krampus in the MachineKeys folder, never run | Door 22, Explorer | Yes |
| 13:49:47 | ns01-tmlab | j.nissen | GET request to 192.168.50.88 through the VPN, from 92.118.204.229 (session 10041), 1874231296 bytes out | Doors 4 and 23, Third-Party Logs | Yes |
| 13:54:37 | TM-AD01 | - (SOC) | SOC collected the ransom note README_RESTORE_FILES.txt (task RM-20261104-00032) | Door 21, Response Management | Yes |
| 13:54:41 | DESKTOP-S0LRJ3V | - (SOC) | SOC collected christmas_card_2026.png (task RM-20261104-00033), which has the handle BLiPBL0P_NDRM4zt3R hidden in its pixels | Door 24, Response Management | Yes |

## Things to search for again
| Type | Value | First seen in | Searched everywhere? |
|------|-------|---------------|----------------------|
| Host | DESKTOP-S0LRJ3V | Door 1 | No |
| IP | 10.255.99.2 (same host) | Door 1 | No |
| Text | ELFCREW-STAGE2 | Door 2 | No |
| IP | 192.168.10.236 (same host) | Door 3 | No |
| File | julebonus_2026.html | Door 3 | No |
| Host | ns01-tmlab | Door 4 | No |
| User | j.nissen | Door 4 | No |
| IP | 92.118.204.229 | Door 4 | No |
| IP | 192.168.50.88 | Door 4 | No |
| CVE | CVE-2026-88771 | Door 6 | No |
| File | receiver.min.css | Bonus 1 | No |
| Text | INDEX: (in the User-Agent) | Bonus 1 | No |
| Host | temper | Door 7 | No |
| File | elfcrew_stage2.dat | Door 7 | No |
| Text | ElfcrewSync | Door 7 | No |
| Text | LOT-1224 | Door 8 | No |
| SHA-256 | 05cbe1fb255cc2b25f42cbcd3a02f9d35ba60bbc5af0f3ebdc00ee18f0d973bd | Door 8 | No |
| Text | NorthPoleSync | Door 9 | No |
| Host | TM-AD01 | Door 9 | No |
| IP | 192.168.10.110 (TM-AD01) | Door 9 | No |
| File | SleighUpdate.msi | Door 10 | No |
| IP | 23.27.143.20 (port 9000) | Door 11 | No |
| File | /var/tmp/.m.py (main.py) | Door 11 | No |
| File | .ctxs.receiver | Door 11 | No |
| File | sam-backup-69d9cd38-6939-4a.hiv | Door 12 | No |
| User | svc_rudolph | Door 14 | No |
| Network | 192.168.50 | Door 15 | No |
| Host | DESKTOP-4GE5HC3 | Door 16 | No |
| Text | JingleUpdateSvc | Door 17 | No |
| Text | 0314b10d-e787-47d0-9f2a-bc8d4f34f7da | Door 17 | No |
| File | rclone.exe | Door 18 | No |
| IP | 192.168.10.33 (DESKTOP-4GE5HC3) | Door 18 | No |
| User | adm.nikolaj | Bonus 3 | No |
| File | naughty_or_nice.bat | Door 19 | No |
| File | santa_x64.exe | Door 20 | No |
| File | README_RESTORE_FILES.txt | Door 21 | No |
| Text | TMLAB-2026-1224 | Door 21 | No |
| File | 7a1c9e44d8f3b2a6e0c5d9f1a3b7c2e8_krampus | Door 22 | No |
| File | christmas_card_2026.png | Door 24 | No |
| Text | BLiPBL0P_NDRM4zt3R | Door 24 | No |

## Answered
- **What did the hidden command do?** Printed "ELFCREW-STAGE2", then waited half a second (Door 2)
- **What started it?** The user pasted it into the Run dialog (Door 2), as told by julebonus_2026.html (Door 3)

## Open questions
- Which user ran the PowerShell command?
- How did the attacker get in?