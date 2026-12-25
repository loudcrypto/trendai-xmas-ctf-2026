## Door 23: Back Up the Chimney | Chapter 4: Christmas Eve | 30 points

- **Question:** How much data did the attacker take out of temper through j.nissen's VPN session? (bytes)
- **Status:** solved
- **Time:** 15:50-16:00 (10 min)
- **Flag:** 1874231296

### What worked

I was a bit surprised by how easy it was to locate the answer. The description sounds more complex than it is.

[Third-Party Logs event](../screenshots/c4-d23-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:49:47 Danish time
- **Host (`endpointHostName`):** ns01-tmlab
- **VPN user:** j.nissen (session 10041, from Door 4)
- **From address:** 92.118.204.229 (from Door 4)
- **Request:** GET to 192.168.50.88 (from Door 4)
- **Data out (`vendorParsed.out`):** 1874231296 bytes (about 1.87 GB)

### Dead ends

None.

### Lesson learned

Sometimes descriptions are easier than they sound.
