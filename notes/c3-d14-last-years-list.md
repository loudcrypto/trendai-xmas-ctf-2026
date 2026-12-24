## Door 14: Last Year's List | Chapter 3: The Buyer Moves | 20 points

- **Question:** Which domain account did the buyer check from the finance PC? (account name)
- **Status:** Solved
- **Time:** 19:33-19:40 (7 min)
- **Flag:** svc_rudolph

### What worked

I used Explorer with Data source / processor set to Endpoint and the search term `"/domain"`. It resulted in 6 events.

![Explorer query and event](../screenshots/c3-d14-answer.png)

### Key evidence

- **Logged:** 2026-11-04 13:47:01 Danish time
- **Host (`endpointHostName`):** DESKTOP-S0LRJ3V
- **User (`logonUser`):** Administrator
- **Command (`objectCmd`):** `"net.exe" user svc_rudolph /domain`

### Dead ends

I couldn't locate it in Observed Attack Techniques. Explorer with the search term `"net user"` didn't work either.

### Lesson learned

Be careful with search parameters.