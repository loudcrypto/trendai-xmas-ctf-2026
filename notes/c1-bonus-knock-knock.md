## Bonus 1: Knock Knock | Chapter 1: The Alert | 30 points

- **Question:** In the NetScaler logs, the exploit request's User-Agent carries a base64-encoded tag after INDEX:. Decode it. What does it say?
- **Status:** Solved
- **Time:** 23:30-23:40
- **Flag:** KNOCK-KNOCK-NISSE

### What worked

I used Explorer with Third-Party Logs as the data source for the NetScaler and searched for `"INDEX"` (Last 30 days). It came back with 5 events. The second event was the right one. It had a Base64 string.

### Key evidence

- **Logged:** 2026-11-04 13:00:36 Danish time
- **Device:** ns01-tmlab (NetScaler)
- **Source IP:** 92.118.204.229 (Los Angeles, US)
- **User:** - (none), session ID 0
- **Request:** POST `/logon/LogonPoint/custom/receiver.min.css`
- **User-Agent:** `Mozilla/5.0 INDEX:S05PQ0stS05PQ0stTklTU0U=`
- **Decoded value:** ?

### Dead ends

None.

### Lesson learned

None.