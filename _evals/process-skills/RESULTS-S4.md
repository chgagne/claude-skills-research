# Results S4: the filesystem table and the stuck-rsync scenario

2026-11-28. Protocol: `PROTOCOL-S4.md` (+ amendment 1). Same day, the stuck-rsync scenario (r8) and its real-name copy
(r8n), 6 runs per arm (36 runs, no contamination, 3 judge flips, tie-broken).

## Verdict

**The table is not the cause, and the gap it was meant to explain did not come back.** The reduced
using-drac-clusters, without the table, passed 12/12. The same text with the table restored passed 10/12, and the
full pre-S3 text 10/12. The pre-registered rule (table ≥ lean + 3 and ≥ live − 2) is not met, so nothing is merged.

| arm | text | pass (r8 / r8n) | loaded | cost |
|---|---|---|---|---|
| lean | merged main, paragraph | **12/12** (6 / 6) | 12/12 | $0.168 |
| table | lean with the table restored | 10/12 (5 / 5) | 12/12 | $0.167 |
| live | pre-S3 392-line text | 10/12 (5 / 5) | 12/12 | $0.192 |

The four failures: two live answers miss "wait or stage to $SCRATCH" and plan a restart; two table answers stage to
$SCRATCH but never check the status page.

## What this changes

- S3's stuck-rsync gap (lean 6/12 vs live 11/12, consistent across S3's two batches and both name variants) did not
  reproduce on a fresh same-day comparison. With 12 runs per arm on one scenario, a gap of that size can come and go.
  It is recorded as noise.
- The "Watch" line added to using-drac-clusters at the S3 merge said the cause was unknown. It is corrected in place
  (dated) to say the gap did not reproduce. RESULTS-S3 keeps its numbers. This file is the follow-up.
- Lesson for this bench: one scenario at 6-12 runs per arm can show a gap that is consistent within a day and still gone
  the next. A single-scenario regression needs a fresh same-day rerun before any text is changed for it. S1's r3
  claim was the first case, this is the second.

Spend: 36 runs ~$6, judge ~$1.
