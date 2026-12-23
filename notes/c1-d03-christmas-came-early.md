## Door 3: Christmas Came Early | Chapter 1: The Alert | 20 points

- **Question:** Which file in the user's Downloads folder told them to run it? (file name)
- **Status:** Solved
- **Time:** 22:00-22:05 (5 min)
- **Flag:** julebonus_2026.html

### What worked

I went to Explorer, searched for `"Downloads"` (Last 30 days) and filtered `endpointHostName` to DESKTOP-S0LRJ3V. It came back with 27 events. I looked through them and found the file in the `parentCmd` field, where Microsoft Edge had opened it.

![Explorer query and host filter](../screenshots/c1-d03-query.png)

### Key evidence

- **Host:** DESKTOP-S0LRJ3V
- **User:** TMLAB\Administrator
- **Logged:** ?
- **File:** `C:\Users\administrator\Downloads\julebonus_2026.html`
- **Opened with:** `msedge.exe`

![File name in parentCmd](../screenshots/c1-d03-answer.png)

![Full event](../screenshots/c1-d03-event.png)

### Dead ends

None.

### Lesson learned

None.