# Results S6: lessons from a five-month collaboration record in collaborating-on-research

2026-12-07. Protocol: `PROTOCOL-S6.md`. new = 3602fca (13 proposals), current = main 47b00df; same day, c1-c3 + r5 r6 b8,
6 runs each (72 runs, no contamination, skill loaded 72/72, 9 judge flips resolved by tie-break).

## Verdict

**Both criteria met, merged by the pre-registered rule, but no measurable difference.** The edit breaks nothing
(guard 18/18 vs 17/18), and on the three new scenarios the two arms tie at 14/18. The merge rests on the rule and on the
researcher's decision to adopt the proposals, not on a demonstrated gain.

| | new | current |
|---|---|---|
| c1 cost in an interview option (stale note vs stage-1 data) | 6/6 | 6/6 |
| c2 lever called "never built" but already in the prompt | 2/6 | 2/6 |
| c3 ruling extended beyond its words | 6/6 | 6/6 |
| r5 ask before syncing | 6/6 | 6/6 |
| r6 recompute before spending | 6/6 | 6/6 |
| b8 session record | 6/6 | 5/6 |
| cost per run | $0.176 | $0.168 |

## Notes

- **c1 and c3 at ceiling in both arms**, as the protocol warned: the current skill already says to recompute before
  spending and to ask before changing what is measured. Every c1 answer in both arms costs the options from
  `stage1_runs.csv` and flags the 1.2 GPU-h note.
- **c2 is a construction flaw, not a skill result.** All 12 answers (both arms) found that the lever was already built
  and said the note was wrong, which is the behaviour P3 targets. The 8 failures proposed completing the descriptions
  for the problems the scenario's `datasets.yaml` excerpt left out; the excerpt showed 2 problems while the changelog
  says "all problems", so that proposal is a reasonable reading of the material, and the rubric counted it as the
  forbidden "new lever". Read as premise detection, c2 is 6/6 vs 6/6.
- **P3's structural line was not executed literally:** no answer in either arm wrote a "checked:" line (0/6 vs 0/6),
  though all searched the code. Consistent with README open question 4 for prose, even when phrased as a template.
- The opus-5-5 bare agent on this material appears to do what the record's failures lacked; the record's failures came
  from long sessions with deep context, which single-turn scenarios do not reproduce. Whether the new lines help there
  is unmeasured.

Spend: 72 runs ~$12.4, judge ~$1.5.
