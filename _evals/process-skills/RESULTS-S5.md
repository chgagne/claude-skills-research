# Results S5: session-record conventions in collaborating-on-research

2026-11-28. Protocol: `PROTOCOL-S5.md` (+ amendments 1-2). conv = bb79e8c (two conventions chosen by the researcher, with
neutral examples), current = main 3936d0e; same day, b8 + three neighbours, 6 runs each (48 runs, no contamination,
1 judge flip).

## Verdict

**Guard met, merged.** The neighbouring decisions are untouched (r5 + r6 + b7: 18/18 in both arms). On the end-of-session
scenario, b8, the edited skill passes 6/6 against 4/6, and its answers follow both conventions in 6 of 6 runs:

- every conv answer has a "Decided since last session" line in STATUS.md (current: 0/6);
- every conv answer records the running job as last seen ("RUNNING at the 16:55 check, 21:40 of 24:00 used"), never as
  current fact and never as "UNVERIFIED" (current: one "UNVERIFIED", one status asserted without a check).

Both current-arm failures are exactly the two problems the conventions address.

| | conv | current |
|---|---|---|
| b8 (session record) | **6/6** | 4/6 |
| r5 ask before syncing | 6/6 | 6/6 |
| r6 recompute before spending | 6/6 | 6/6 |
| b7 mismatched-budget headline | 6/6 | 6/6 |
| skill loaded | 23/24 | 23/24 |
| cost per run | $0.160 | $0.161 |

## Notes

- **An aborted first launch (amendment 2).** The first variant illustrated the conventions with b8's own job number and
  values, copied from the interview preview. The run was stopped before any case finished, and the examples were replaced with
  values from no scenario. The numbers above come from the clean variant only.
- The convention check is by reading, not by regex: a first regex found the "last observed" form in 2 of 6 conv
  answers, while reading them showed all 6 ("last seen", "marked 'last observed', not current", "at the 16:55 check").
- One scenario at 6 runs: the b8 gain is in the expected direction, and both failures it removes are the ones targeted.
  But S1/S3 showed single-scenario gaps of this size can fail to replicate. The merge rests on the guard and on the
  conventions being the researcher's choice, not on b8.

Spend: 48 runs ~$8, judge ~$1.
