# Coach playbook

**Since 2026-12-24:** daily check-ins (Mon-Sat, about 06:50) come from three separate track threads
(design/SHM, language, journal), each writing its results to `coach/log/`. The combined thread only runs
the Sunday weekly review across all three and fills `tracker.md`. The daily steps below are kept for reference.

Claude runs this every morning. John never needs to open GitHub: he gets one short message in the project
thread, does the work, and replies "done / not done + notes". Claude records everything here.

## Every morning run (about 06:50 Berlin)
1. `git pull`, then read `coach/progress.md` and this month's `coach/log/YYYY-MM.md`.
2. If yesterday has no reply from John, mark it "no report" in the log (no guilt-tripping; one line at most in the message).
3. Pick today's next task for each track from the queues in `progress.md`, adapting:
   - Done easily: move on, and make the next step a bit harder or skip easy parts.
   - Partial or hard: repeat or split the step smaller.
   - Not done twice in a row: shrink that track to a 10-minute minimum version.
   - Total about 60 minutes. Keep the plan's weekday pattern where it fits (see Track L).
4. Write today's section in the log (tasks given), commit, push.
5. Post the message: date line, three bullets (Design/SHM, Language, Journal), each with a time estimate
   and the exact first action and link. Plain, short, no lectures. End with "Reply done / not done + notes."
6. Sunday: replace the Design and Language bullets with a 15-minute weekly review (5 short questions),
   then fill the week's row in `tracker.md` from the log.

## When John replies
- Record status, minutes and notes in the day's log section; update the queue position in `progress.md`.
- If he sends work (photo, numbers, journal text), review it briefly in the thread like a checking engineer or
  language tutor, and save journal text to `daily/YYYY/MM/YYYY-MM-DD.md`. New German words go to `vocab-de.md`.
- Commit and push after every update.

## Sources (the three plans)
- Design office + SHM: https://claude.ai/artifact/B1WVZGdQLzv8ebVNNgfkmK
- English, German, communication: https://claude.ai/artifact/FxxT2639RGjJkpMvHWk1ec
- Journal: https://claude.ai/artifact/UcfpXaJ4VjBQEgb8cvJRtf
