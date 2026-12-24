## Door 8: The Gift Tag | Chapter 2: For Sale | 20 points

- **Question:** Open the second stage the SOC collected. Which lot number is this access being sold as?
- **Status:** Solved
- **Time:** 07:32-07:42 (10 min)
- **Flag:** LOT-1224

### What worked

Not all of the collected files worked. Only the latest one didn't give me an error, and I was able to proceed with the download. To be more precise, the one from 2026-11-04 13:58:06 worked.

![Collect File tasks in Response Management](../screenshots/c2-d08-query.png)

I then extracted the archive in the Mac terminal:

```bash
keka 7zz x XDR_ResponseApp_CollectFile_RM-20261104-00031_11c6ea01-304d-4ac8-a01e-c29508ff4aa3_20261104T125437Z.7z -od08
```

![Extracted archive](../screenshots/c2-d08-extract.png)

### Key evidence

- **Task ID:** RM-20261104-00031 (Collect File)
- **File:** elfcrew_stage2.dat
- **Size:** 328 bytes
- **File date:** 4 Nov 13:41
- **Archive type:** Zip, although its name ends in `.7z`
- **SHA-256:** `05cbe1fb255cc2b25f42cbcd3a02f9d35ba60bbc5af0f3ebdc00ee18f0d973bd`
- **Content of the file:**

```text
# sync agent configuration
[agent]
build    = 2026.12.1
checkin  = 1224s
relay    = https://temper/
[listing]
lot      = LOT-1224
status   = SOLD - hand over before 20 Dec
includes = VPN session (finance), finance workstation (domain admin signed in), staging relay
note     = buyer takes it from here. do not burn the session.
```

![Content of elfcrew_stage2.dat](../screenshots/c2-d08-answer.png)

### Dead ends

None.

### Lesson learned

None.