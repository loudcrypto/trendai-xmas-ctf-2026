# Vision One field guide

**Incident window:** 4 Nov 2026, 12:50-14:00 Danish time (11:50-13:00 UTC)

## I want to find...

| I want to find... | Go to | Use |
|---|---|---|
| A program that was started | Explorer > Endpoint | `objectCmd` |
| What started a program | Explorer > Endpoint | `processCmd` |
| A file that was written, or where a program is stored | Explorer > Endpoint | `objectFilePath` |
| A registry change | Explorer > Endpoint | `objectRegistryKeyHandle` |
| Everything on one machine | Explorer > Endpoint | `endpointHostName` |
| NetScaler activity | Explorer > Third-Party Logs | Free text: `*word*` |
| Which alerts were raised | Workbench | Search box |
| Why an alert or case was closed | Case Management | Findings column, comments |
| Smaller detections on a machine | Observed Attack Techniques | Machine name |
| Background on an attacker, address or vulnerability | Threat Intelligence > Intelligence Reports | |
| A file the SOC collected | Response Management | Collect File task |
| Decoded text | [CyberChef](https://gchq.github.io/CyberChef) | For example, From Base64 |

## Explorer

Most answers are here. It used to be called Search.

1. Choose the **data source**:
   - **Endpoint**: PCs and servers
   - **Third-Party Logs**: NetScaler gateway
   - Avoid **All**: the NetScaler lines get lost among endpoint events
2. Set a **custom time range** to the incident window.
3. Run the query.
4. **Click a result** to see all its fields.

### Writing a query

| Rule | Example |
|---|---|
| Search one field with `field:value` | `endpointHostName:DESKTOP-ABC123` |
| `*` matches anything | `objectCmd:*msiexec*` |
| Combine with `and` / `or` | `endpointHostName:DESKTOP-ABC123 and objectCmd:*ping*` |
| Third-Party Logs: free text only, field searches find nothing | `*j.doe*` or `*10.1.2.3*` |

### The five key fields

| Field | What it holds |
|---|---|
| `endpointHostName` | The machine the event happened on |
| `objectCmd` | Command line of the program that **was started** |
| `processCmd` | Command line of the program that **started it** |
| `objectFilePath` | Full path of a file written, or of a program started |
| `objectRegistryKeyHandle` | A registry key that was changed |

**Remember:** `process...` is the one acting. `object...` is what it acted on.

    processCmd (parent)  --starts-->  objectCmd (child)

### Process event or file event?

| | `objectFilePath` | `objectCmd` | Meaning |
|---|---|---|---|
| Process event | Yes | Yes | The program was started |
| File event | Yes | No | The file was only written, never run. No alert either |

## The other places

### Observed Attack Techniques
Smaller detections that didn't become alerts. It opens showing almost nothing, so:
1. Set **Event severity** to **All**
2. Set **Detected** to **Last 12 hours**
3. Type the machine name in capitals without the domain, such as `TM-AD01`, or leave it blank
4. Click **Apply**
5. Click the arrow beside a detection to see its command line
6. Check the **Detected** time: some are from before the incident

### Workbench
- Alert names, times and the search box work. Closed alerts are listed too.
- The **Findings** column shows how each alert was closed.
- Opening an alert and the impact scope icons **don't work** in this copy.
- **Don't change the filters.** They get stuck.

### Case Management
- Every Workbench alert has a case here.
- Read the **comments**: they explain the analyst's decision.
- Use one **Findings** filter choice at a time.

### Response Management
1. Find the newest **Collect File** task for the file (the top one)
2. Choose **Download File** and copy the password from the dialog
3. Open the archive with **Keka**

## Good to know

- `temper-agent.exe` starts many of the attacker's commands. Read what it started and ignore the agent itself.
- A machine can appear with or without its domain: `desktop-abc123` and `desktop-abc123.tmlab.dk` are the same.
- Every door says how to find its answer.

## No results? Check in this order

1. Time range: right date, right time zone?
2. Data source: Endpoint or Third-Party Logs?
3. `*` on both sides of the word?
4. Right field: started program or parent?
5. Machine name: with or without the domain?
6. Field search in Third-Party Logs? Use free text instead.

## My own queries

| Door | Query | What it found |
|---|---|---|
| | | |
