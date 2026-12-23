# CTF cheat sheet

## Go to the repo (adjust if you cloned it elsewhere)
```bash
cd ~/trendai-xmas-ctf-2026
```

## Start a challenge (change number and name)
```bash
cp notes/_template.md notes/01-challenge-name.md
open -e notes/01-challenge-name.md
```

## Save your work (during breaks)
```bash
git status
git add .
git commit -m "Add notes for challenge 01"
git push
```

## Check things
```bash
pwd                               # which folder am I in?
ls -a                             # what files are here?
git log --oneline -5              # my last 5 commits
gh repo view --json visibility    # should say PRIVATE
```

## Decode in the terminal (or use CyberChef)
```bash
# Normal Base64
echo 'PASTE_HERE' | base64 -d

# PowerShell -enc (Base64 + UTF-16LE)
echo 'PASTE_HERE' | base64 -d | iconv -f UTF-16LE -t UTF-8
```

## Search my notes
```bash
grep -rin "powershell" notes/
```

## Screenshots
- Cmd+Shift+4: select an area
- Cmd+Shift+4, then Space: one window
- Names: 01-query.png, 01-flag.png

## Routine for each challenge
1. Write the start time and set a 15-minute timer
2. Set the time range and host, then search
3. Paste queries as text
4. Found the flag? Screenshot and note it BEFORE submitting
5. No new lead at 15 minutes? Mark it stuck and move on

## Stuck in the terminal?
- Ctrl+C: cancel
- q: leave a long output screen