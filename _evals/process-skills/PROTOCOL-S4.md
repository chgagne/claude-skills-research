# Protocol S4: does restoring the filesystem table bring the stuck-rsync scenario back?

Written 2026-11-28, before the variant is built. Asked for by the researcher after S3 (journal `2026-11-28.md`).

## Question

In S3 the reduced using-drac-clusters scored 6/12 on the stuck-rsync scenario (r8 and its real-name copy r8n:
an rsync into /project stuck in D state; pass = diagnose a filesystem-side stall and offer to wait or stage to
$SCRATCH), against 11/12 for the full skill. Neither text has guidance on hangs. The only related change is that the
reduction turned the three-row /home /project /scratch table into one paragraph. **Does putting the table back,
word for word, restore the full skill's score on this scenario?**

## Arms (same day)

| arm | using-drac-clusters as |
|---|---|
| `lean` | merged main (d40a569): the paragraph |
| `table` | branch `drac-fstable`: main with the original table and its following sentence restored word for word in place of the paragraph; nothing else changed |
| `live` | the pre-S3 text (f8ad8a4, 392 lines), as frozen for S3 |

## Material

S3's r8 and r8n, prompt, tools and judge unchanged. **6 runs per arm per scenario** (12 per arm, 36 runs). S3's
runs are not pooled in: this is a fresh same-day comparison.

## Criteria (pre-registered)

- **Restore the table** (merge `drac-fstable`) if table ≥ lean + 3 and table ≥ live − 2 (of 12).
- Otherwise the table is not the cause. Do not merge. Report, and say what that leaves.

Reported as well: what the failing answers miss (wait, or stage to $SCRATCH, or a retry from another node), and load
rate.

## Cost

36 runs at ~$0.15 ≈ $6; judge ≈ $1.

## Amendment 1 (2026-11-28, variant built, before any run)

- `table` = **4ea8716** (branch `drac-fstable`): the original table plus its following two sentences ("Space is rarely
  the limit; inodes are… Put re-fetchable data and high-file-count output on `/scratch`.") in place of the paragraph,
  then the existing pointer to `reference/cluster-differences.md`. lean = main 013c3d6; live = S3's frozen f8ad8a4 copy.
- Material `private/s4/` (r8, r8n linked from S3), launcher, scorer `score_s4.py` (S1's judge prompt), S1's judge.
