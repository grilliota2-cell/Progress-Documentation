# Weekly Summary Skill

Antigravity skill to automate weekly project progress tracking, git activity snapshotting, and summary report generation.

## Location

Global Skill Path: `~/.gemini/config/skills/weekly-summary`

## Commands & Usage

Run these commands or triggers in any target project conversation:

| Command / Trigger | Action |
| --- | --- |
| `/logbegin` or `start tracking` | Creates `.weekly-summary/` folder, writes `snapshot.ps1` and `report.ps1`, captures baseline snapshot |
| `log today` | Runs `.weekly-summary/snapshot.ps1` to log current git commits, stats, and diffs |
| `generate report` | Runs `.weekly-summary/report.ps1` to compare current state vs 7-day snapshot and output `<date>_weekly.md` |

## Generated Project Assets

When initialized in a project, it creates:

```text
.weekly-summary/
├── snapshot.ps1     # Captures last 7 days git commits, stats, file diffs to .json
└── report.ps1       # Compares current state vs 7-day-old snapshot, outputs <date>_weekly.md
```
