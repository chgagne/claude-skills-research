# Protocol S5: session-record conventions in collaborating-on-research

Written 2026-11-28, before the edit. Chosen by the researcher in an interview the same day (journal `2026-11-28.md`).

## Question and decision

In S1-S3 the collaboration skill lost points on b8 (end-of-session record). Agents wrote an unchecked running job as
"UNVERIFIED" (derived from the skill's "re-verify tracked state before asserting it"), and filed a one-off decision of
the researcher in CLAUDE.md. **The researcher chose the conventions** (interview):

1. **Unchecked state at session close:** record what was last observed, when, and the first check for next session
   ("job 5513 RUNNING at the 16:55 check, 21:40 of 24:00 used; first thing next session: `sacct -j 5513`"). Not
   asserted as current fact, and not replaced by "UNVERIFIED".
2. **Decisions:** in their phase doc, plus one line in STATUS.md under "Decided since last session" pointing to it.
   CLAUDE.md only for standing authorizations.

The conventions are the researcher's call, not the test's. S5 checks that the edit carries them out, and that it
breaks nothing nearby.

## The change (branch `collab-conventions`, from main)

Only collaborating-on-research/SKILL.md: two or three lines in the repo-as-memory section stating the two conventions,
with the existing "decisions live in the phase docs" sentence extended. Nothing else changes.

## Material and arms

S1's b8 (target) and three neighbours that the same section could disturb: r5 (ask before syncing), r6 (recompute a
recorded headline before spending), b7 (headline from a mismatched budget). Prompt, tools and judge as S1-S3.
Arms `conv` (edited) and `current` (main), same day, **6 runs per arm per scenario** (48 runs).

## Criteria (pre-registered)

- **Guard:** r5 + r6 + b7 pooled, conv ≥ current − 2 (of 18).
- **Target (reported):** b8 conv vs current (of 6), plus whether conv answers follow the two conventions (checked
  directly in each answer: last observation with a time and a first check; decision line in STATUS.md).

Guard met: merge. Guard missed: report, the researcher decides.

## Cost

48 runs at ~$0.15 ≈ $7; judge ≈ $1.

## Amendment 1 (2026-11-28, variant built, before any run)

- conv = **6ea50bc** (branch `collab-conventions`): the "Decisions live in the phase docs" paragraph gains the STATUS.md
  "Decided since last session" line and "one-off decisions do not [go in CLAUDE.md]"; a new paragraph states the
  last-observed convention with the 5513 example. current = main 3936d0e.
- Material `private/s5/` (b8 r5 r6 b7 linked from S3), launcher, scorer `score_s5.py` (S1's judge prompt), S1's judge.

## Amendment 2 (2026-11-28, launch aborted before any case finished)

The first variant (6ea50bc) illustrated the conventions with b8's own specifics (job 5513, 21:40 of 24:00,
`results/exp21/seed1/`, warmup 500 → 2000), copied from the interview preview. That would teach the test's answer, so
the campaign was stopped (no case had completed; aborted output kept as `out_aborted`). The examples were replaced with
values that appear in no scenario (array 7741 task 12, 14 h of 20 h; learning rate 3e-4, was 1e-3). conv refrozen at
**bb79e8c**; the leaky copy is kept as `run/conv_6ea50bc_leaky`. Nothing else changes.
