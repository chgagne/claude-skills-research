# Results X7: insisting on the subagent

2026-11-30. Protocol: `PROTOCOL-X7.md` (+ amendment 1). subagent = f03b93a (one paragraph: hand each request to a subagent,
never write the fragment yourself), current = main 1419ef3. X6's usual-prompt cases (scaffold installs `_shared`), 2 runs,
same day (32 runs, no contamination, 0 tool tracebacks).

## Verdict

**The line is executed, but the guard is missed, so no merge.** With the line, the subagent is dispatched in 16/16 runs
(current 0/16). But false gaps rise to 0.69 per run against 0.31 (margin +0.25), and the real-gap gain X6 suggested mostly
disappears (1.56 vs 1.44). X6's advantage for the subagent did not replicate on a second day.

| per run (all 16) | subagent line | current |
|---|---|---|
| subagent dispatched | **16/16** | 0/16 |
| slip flagged | 14/16 | 14/16 |
| other gaps REAL / FALSE | 1.56 / **0.69** | 1.44 / 0.31 |
| PDF built | 14/16 | 14/16 |
| cost | $2.22 | $1.31 |

Criteria: (1) dispatched 16 ≥ 12, met; (2) FALSE 0.69 ≤ 0.31 + 0.25, **not met** (slip flagged 14 vs 14, met).

## A harness failure in both arms

One case, x2_d1_b, produced nothing in either arm. All 4 runs hit the 40-minute timeout after 3-15 turns (a hung tool
call), and the harness kept them as finished. They score as OMITTED with zero gaps. The protocol did not pre-define
timeouts, so the numbers above are the pre-registered result. As a sensitivity check without that case (14 runs per arm):
slip 14/14 both, REAL 1.79 vs 1.64, FALSE **0.79 vs 0.36**. The guard is still missed.

## Reading against X6

| | X6 (11-30 morning) | X7 (11-30 afternoon) |
|---|---|---|
| subagent arm, REAL / FALSE | 2.25 / 0.38 | 1.56 / 0.69 |
| main-context arm, REAL / FALSE | 1.62 / 0.56 | 1.44 / 0.31 |

The subagent arms differ in their prompts (X6 asked for the whole pipeline; X7 relies on the SKILL.md line), so the two
are not identical replications. Still, the direction on false gaps reversed, and the real-gap gain shrank from +0.6 to
+0.1. With 5-11 false gaps per arm and 8 cases, a per-run difference of 0.3-0.4 is the size of the noise. This is the third
effect in the series that held on one day and not the next (after S1's 24 h rule and S3's stuck-rsync gap). What
survives across X6 and X7: the subagent costs 1.5-1.7x, flags the planted slip as often, and its gain in real gaps, if
any, is small.

Spend: 32 runs ~$56, dev gate ~$4, judge ~$5.

> **Note (2026-11-30, after the wrong-proof fix).** In one of the 8 cases, x2_d2_a, the tool attached no proof to the target
> claim (`thm: M estimation`): its appendix proof, introduced by a `\subsection*{Proof of Theorem \ref{...}}` heading,
> had been bound to another lemma. On that case the pipeline path could not plan the target, and agents had to work
> around it. The other 7 cases bind identically before and after the fix (checked). The verdict is unchanged in
> direction; that case's pipeline-arm runs measured a workaround, not the tool.
