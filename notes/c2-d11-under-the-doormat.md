## Door 11: Under the Doormat | Chapter 2: For Sale | 30 points

- **Question:** Which file did the attacker plant on the NetScaler appliance to get back in? (full path, from the NetScaler logs)
- **Status:** Solved
- **Time:** 10:31-10:42, 11:10-11:22 (23 min)
- **Flag:** /var/netscaler/logon/LogonPoint/custom/.ctxs.receiver

### What worked

I used Explorer with Data source / processor set to Third-Party Logs and the search term `"EVENT bash"`. It returned 3 events.

![Explorer query and event](../screenshots/c2-d11-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:00:45 Danish time
- **Device (`dvchost`):** ns01-tmlab
- **Description:** `EVENT bash: wrote /var/netscaler/logon/LogonPoint/custom/.ctxs.receiver (0644, uid=0); alias receiver.min.css -> .ctxs.receiver`

### Dead ends

I tried to read https://www.picussecurity.com/resource/blog/cve-2026-88771-citrix-netscaler-pre-auth-command-injection-explained to find the injection indicators and then query them in Explorer. It wasn't the right strategy.

### Lesson learned

Read descriptions more thoroughly.