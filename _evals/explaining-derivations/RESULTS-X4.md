# Results X4: keep or drop explaining-derivations' pipeline

2026-11-29. Protocol: `PROTOCOL-X4.md` (+ amendments 1-2). Skill frozen at main 33617f4 in both arms; X2's 8 cases, 2 runs
per arm, same day (32 runs, no contamination after amendment 2). Plant judge as X2 (0 flips). The other-gaps judge got
the whole original paper for the first time.

## Verdict

> **Correction (2026-11-29, found in X5).** The skill's `run-explain.py` crashed with an ImportError in every run of
> this protocol (the scaffold never installed `_shared/latexmath`). So the "pipeline" arm did not use the tool's
> request/assemble path. Asked for the pipeline, the agents dispatched a subagent themselves and wrote the gap ledger by
> hand. The numbers below compare that hand-run workflow with a single-pass companion, and they stand as such. They do not
> measure the tool. The "keep" decision rests on the hand-run workflow. See `RESULTS-X5.md`.


**Keep the pipeline. It is not worse, and it finds more real gaps.** When the prompt asks for it, the agent really uses
it (16/16 runs: subagent dispatched, `gaps.json` written). Its companions flag the planted slip as often (16/16 both) and
raise about one more gap per run that the judge, reading the whole paper, confirms in the original: 2.81 vs 1.81 per run.
FALSE gaps rise from 0.19 to 0.38 per run, inside the pre-registered margin (+0.25). The cost is 2.8 times higher ($2.93 vs
$1.04 per run).

| per run | pipeline (asked for) | hand-written (usual prompt) |
|---|---|---|
| planted slip flagged at the step | 16/16 | 16/16 |
| other gaps judged REAL | **2.81** | 1.81 |
| other gaps judged FALSE | 0.38 | 0.19 |
| misstatements of the source | 0.00 | 0.00 |
| PDF built | 16/16 | 16/16 |
| pipeline actually used | 16/16 | 0/16 |
| subagents per run | 1.2 | 0 |
| cost | $2.93 | $1.04 |

Rule: drop if FALSE(pipeline) > FALSE(hand) + 0.25 (0.38 vs 0.19: no) or flagged(pipeline) < flagged(hand) − 1 (16 vs 16: no):
**keep**.

## What the extra gaps are

A sample of the pipeline arm's REAL gaps, read against the judge's reasons: a nonlinear flow map treated as linear in a
displayed chain; a summation index in a proof that contradicts the definition in Section 3; a theorem applied to functions
never shown to satisfy its hypothesis; a step from sub-Gaussianity to finite second moments left unstated. A few are
trivial (an absorption of e^{-cn} into C/√n left implicit). The FALSE ones are mostly over-cautious complaints that the
paper answers elsewhere (a standing assumption, a case handled in a remark). This is the skill's thesis in the data: a
step that resists being made explicit, by a subagent working from the frozen request, points at something in the proof.

## What this leaves

- The pipeline earns its place but is skipped by default (X3: 0/32 with the usual prompt; here 0/16). Whether SKILL.md
  should steer toward it, for example for load-bearing proofs at 2.8 times the cost, is a separate decision. Not tested here.
- Amendment 2 narrowed the contamination rule after the runs and before any verdict was read. Two pipeline runs had
  matched a title-word rule through Bash heredocs that wrote the companion, and the runs had no web tools.
- The whole-paper judge removes the context problem of X3. It is new, so its labels have no cross-day comparison yet.

Spend: 32 runs ~$63, judge ~$5.
