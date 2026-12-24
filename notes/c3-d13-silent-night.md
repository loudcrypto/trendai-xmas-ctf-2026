## Door 13: Silent Night | Chapter 3: The Buyer Moves | 30 points

- **Question:** Which of the attacker's alerts did the night shift close as a false positive? (the case's name, which is also the alert's)
- **Status:** Solved
- **Time:** 19:27-19:30 (3 min)
- **Flag:** [Threat Hunting] BITSAdmin Job Execution

### What worked

I went to Workbench and opened the All Alerts tab. In the Findings column, I saw an alert marked as "False positive".

![Workbench alert list](../screenshots/c3-d13-answer.png)

### Key evidence

- **Workbench ID:** WB-11764-20261104-00061
- **Model name:** [Threat Hunting] BITSAdmin Job Execution
- **Created:** 2026-11-04 13:44:35 Danish time
- **Severity:** Low (score 36)
- **Findings:** False positive
- **Case:** CL-11-00027-20261104-00027

### Dead ends

None.

### Lesson learned

None.