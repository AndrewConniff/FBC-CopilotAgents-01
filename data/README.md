# Lab files - Scheduling investigations with Copilot agents

Synthetic Media & Communications staffing cohorts for Adatum Corporation.
Your Data Steward copies these files into a Lab files library in your team's SharePoint site (or a OneDrive folder),
checks every file against data-manifest.xlsx (names, sheets, row counts, Sum of Staff, Sum of ElapsedMinutes)
and records the library URL as the team's single source of truth. The agent uses that library as knowledge.

| File | Used by | Purpose |
| --- | --- | --- |
| data-manifest.xlsx | Challenge 0 onward | In-scope files with sheets, row counts and control totals: your source-of-truth check |
| detect-shifts.xlsx | Challenges 0-1 | Initial one-day packet: Optimized and Published shifts (one sheet) |
| detect-requirements.xlsx | Challenges 0-1 | Staffing requirements and forecast demand (one sheet) |
| test-broken-shifts.xlsx | Challenge 1 | Invalid input (duplicate row, negative minutes) that must fail validation |
| detect-shifts.csv, detect-requirements.csv | Any | Copies for your own Excel spot checks |
| packet-detect.txt | All | Packet range, columns and rules |
| evidence-contract.txt | All | Input, evidence and authority boundaries |

Keep the originals unchanged. The coach releases later packets at Challenge 2 and Challenge 4.
Do not infer business causes from arithmetic.
