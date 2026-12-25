## Door 21: The Receipt | Chapter 4: Christmas Eve | 30 points

- **Question:** Read the ransom note the SOC collected from the domain controller. What reference ID does it give?
- **Status:** Solved
- **Time:** 15:15-15:20 (5 min)
- **Flag:** TMLAB-2026-1224

### What worked

It was easy to locate the file using Response Management.

![Response Management task](../screenshots/c4-d21-query.png)
![Collected file](../screenshots/c4-d21-file.png)
![Text of the ransom note](../screenshots/c4-d21-answer.png)

### Key evidence

- **Task:** RM-20261104-00032, Collect File, last updated 2026-11-04 13:56:50 Danish time
- **Host:** TM-AD01 (the `endpointGuid` in the archive's name, 0f57e701-4749-3025-0072-db5f9f0781c2, is the same as in Door 19)
- **Collected:** 2026-11-04 13:54:37 Danish time (12:54:37 UTC in the archive's name)
- **File:** README_RESTORE_FILES.txt (98 bytes)
- **SHA-256:** ?
- **Reference ID in the text:** TMLAB-2026-1224

### Dead ends

None.

### Lesson learned

None.