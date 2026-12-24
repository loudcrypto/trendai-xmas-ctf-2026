## Door 6: Known Bad | Chapter 1: The Alert | 30 points

- **Question:** Which vulnerability did the attacker exploit on the NetScaler gateway? (CVE-YYYY-NNNNN)
- **Status:** Solved
- **Time:** 22:38-22:41 (3 min)
- **Flag:** CVE-2026-88771

### What worked

I found the answer in the Threat Intelligence Hub, in the report "NetScaler Exploitation via CVE-2026-88771 Command Injection". It was easy to find. How I got to the report: ?

### Key evidence

- **Report type:** Emerging Threat
- **Vulnerability:** pre-authentication command injection in Citrix NetScaler ADC and Gateway
- **First seen / last seen:** October 2026
- **Report last updated:** 2026-10-06 04:34:29
- **Linked Workbench alert:** WB-11764-20261019-00033
- **Linked case:** CL-11-00027-20261019-00018
- **Last sweep:** 2026-10-19 16:07:42
- **Matching event in the NetScaler logs:** ?

![Threat Intelligence report](../screenshots/c1-d06-answer.png)

### Dead ends

None.

### Lesson learned

None.