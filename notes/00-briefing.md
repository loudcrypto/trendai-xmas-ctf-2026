# Tinsel & Mistletoe CTF: briefing

**Vision One:** https://replay.trendcyberrange.com/index.html?replay_site=12
(open in a new tab; it signs you in automatically)
**Incident window:** 4 Nov 2026, 12:50-14:00 Danish time (11:50-13:00 UTC)
**Game ends:** 31 Dec 2026, 18:00 CET

## Mission
Hidden PowerShell alert on a Finance workstation -> how the attacker
got in -> the domain controller -> who is behind it.

## Company
- TMLAB: Windows domain
- ns01-tmlab: Citrix NetScaler gateway for home workers
- TM-AD01: domain controller and file shares, including Finance
- temper: internal update server for every PC

## Rules
- 4 chapters of 6 doors, plus a bonus door each. Solve one to open the next.
- Each answer is one value. Case doesn't matter. Wrong answers are free.
- Hints cost 20%, 40% and 40% of the points. The third gives the answer.
- Look, don't touch: no closing, assigning, commenting or response actions.

## Where to look
- Explorer: all raw data. Endpoint = PCs and servers, Third-Party Logs =
  NetScaler (wildcards like *name* work). Set the incident window first.
- Observed Attack Techniques: severity All, Last 12 hours, machine name
  blank or like TM-AD01. Arrow = command line. Check the Detected time.
- Workbench: alert names and times, search box only.
- Case Management: cases and comments, one Findings filter at a time.
- Response Management: newest Collect File task. Open with Keka, using
  the password shown at download.
- Global search: addresses from the doors. Wait 10-15 seconds.
- Threat Intelligence: also available.

## Doesn't work
- Opening single Workbench alerts, or Impact scope icons
- Changing Workbench filters (they stick; use a private window if empty)
- Three-dot menus in Explorer and Observed Attack Techniques
- 404 or "temporary issue": not part of the puzzle, move on

## Ignore
- temper-agent.exe itself, but NOT what it starts
- Restores of temper-agent.exe
- The name similarity: temper-agent.exe is unrelated to the temper server

## Fixes
- Black page: put English (United States) first in the browser's
  languages, close the tab and reopen the link. Not Safari.
- Company name gone after a reload: reopen the link.