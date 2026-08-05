---
name: weekly-summary
description: Set up, record, or generate weekly project progress summaries and snapshots.
---

# Weekly Summary Tracker

When the user asks to start logging, generate reports, or set up tracking:

1. **Initialize (`/logbegin` or "start tracking"):**
   - Create `.weekly-summary/` directory in current working project.
   - Write `.weekly-summary/snapshot.ps1` (captures last 7 days git commits, stats, file diffs to `.json`).
   - Write `.weekly-summary/report.ps1` (compares current state vs 7-day-old snapshot, outputs `<date>_weekly.md`).
   - Take baseline snapshot immediately.

2. **Snapshot ("log today"):**
   - Run `.weekly-summary/snapshot.ps1`.

3. **Report ("generate report"):**
   - Run `.weekly-summary/report.ps1` and open the generated Markdown report.
