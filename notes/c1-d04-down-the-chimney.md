## Door 4: Down the Chimney | Chapter 1: The Alert | 20 points

- **Question:** Whose VPN session uploaded the lure file to the Finance share? (account name)
- **Status:** solved
- **Time:** 22:15-22:25 (10 min)
- **Flag:** j.nissen

### What worked

I went to Explorer, chose Third-Party Logs as the data source and searched for `"VPN"` (Last 30 days). It came back with 22 events. I just took the first entry, found the account name in the `description` field and answered the challenge with it.

![Explorer query and NetScaler event](../screenshots/c1-d04-query.png)

### Key evidence

- **Device:** ns01-tmlab (NetScaler)
- **User:** j.nissen
- **Source IP:** 92.118.204.229 (Los Angeles, US)
- **Session ID:** 10041
- **Upload event (PUT):** ?

![User in the description field](../screenshots/c1-d04-answer.png)

### Dead ends

None.

### Lesson learned

Technically, I didn't answer the question, but my answer was accepted because the account name was correct. I short-circuited the challenge, in a way.