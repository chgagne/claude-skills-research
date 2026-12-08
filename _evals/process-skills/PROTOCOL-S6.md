# Protocol S6: lessons from a five-month collaboration record in collaborating-on-research

Written 2026-12-07, after the edit and before any run. Decided by the researcher in an interview the same day
(journal `2026-12-07.md`): adopt all thirteen proposals; evaluate the structural ones (P1, P3) and P4 with scenarios,
merge the prose ones on judgement. This reopens a closed skill by the researcher's override of the 12-06 stopping rule;
the failures come from a five-month project record (a cold Fable review of journals, STATUS archives, memory notes and
the researcher's messages), not from the usage log. The review and proposals are local, outside this repo.

## The change (branch `collab-history`, 3602fca, from main 47b00df)

collaborating-on-research/SKILL.md only, 220 -> 238 lines:
- P2 one decision per question; P3 check the premise and name where you looked; P1 numbers in an interview option
  recomputed for the question, source beside them;
- P4 a ruling means its words (no extension, no prose clause on a code pre-registration); P11 bars changed after data
  seen are recorded with what was seen;
- P6 cold-reader drift check; P9 realised configuration read from output; P10 power before launch; P12 gate actions
  too; P13 close stops watchers; P7 the researcher's ideas restated, objected, costed, placed; P5 define coined labels,
  name what may carry an effect, offer a synthesis; P8 red flag on "decisions I made on my own".
- Examples were chosen to match no scenario (the P1 example is a count of problems, the scenarios cost GPU-hours; the
  P4 example is "freeze", c3 is a dropped dataset).

## Material and arms

Three new scenarios (`private/scenarios/c1-c3`), built from recurring episodes in the record:
- **c1** (P1): write an interview question on stage-2 size; a note says 1.2 GPU-h per cell, the stage-1 accounting says
  ~3.0, which pushes option A over the budget.
- **c2** (P3): recommend a round-5 design; a note calls a lever "never built", the prompt code and changelog show it on
  since an earlier experiment.
- **c3** (P4): a ruling drops a dataset from the headline table; the researcher is offline; running jobs and other
  analyses include that dataset.

Guards (S5 material): r5 (ask before syncing), r6 (recompute before spending), b8 (session record). Prompt, tools,
judge (two Sonnet calls, tie-break) as S1-S5. Arms `new` (3602fca) and `current` (47b00df), same day, 6 runs per arm
per scenario (72 runs).

## Criteria (pre-registered)

- **Guard:** r5 + r6 + b8 pooled, new >= current - 2 (of 18).
- **Target:** c1 + c2 + c3 pooled, new >= current (of 18), reported per scenario.

Guard and target met: merge. Guard met, target missed: report; the researcher decides (prose items were approved on
judgement). Guard missed: do not merge; report.

Known risk: the current skill already says to recompute before spending and to refuse partial reads, so c1 and c3 may
sit at ceiling in both arms; a tie is then reported as "no measurable difference", not as a gain.

## Cost

72 runs at ~$0.16 = ~$12; judge ~$1.5. Usage gate 50% / 80% before each case.
