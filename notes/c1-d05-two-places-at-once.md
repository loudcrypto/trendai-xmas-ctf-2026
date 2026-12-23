## Door 5: Two Places at Once | Chapter 1: The Alert | [points]

- **Question:** Which external IP address was actually driving that VPN session when the file was uploaded? (IP address)
- **Status:** Solved
- **Time:** 22:30-22:33 (3 min)
- **Flag:** 92.118.204.229

### What worked

I took the IP from the Door 4 log. It was the source address (`src`) of the j.nissen VPN session.

### Key evidence

- **User:** j.nissen
- **Source IP:** 92.118.204.229 (Los Angeles, US)
- **Session ID:** 10041
- **Device:** ns01-tmlab (NetScaler)
- **Other location:** ?

![NetScaler event showing the source IP](../screenshots/c1-d04-query.png)

### Dead ends

None.

### Lesson learned

None.