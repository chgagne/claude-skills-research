# Results X5: steering toward the pipeline, and the harness defect it exposed

2026-11-29. Protocol: `PROTOCOL-X5.md` (+ amendment 1). steered = 4abd0f6, current = main 7dc46a6, X2's 8 cases with the
usual prompt, 2 runs, same day (32 runs, no contamination).

## Verdict

**Not merged: the test could not measure what it was built for.** On paper both criteria are met (pipeline "used" in
15/16 steered runs, guard met). But the steered runs dispatched no subagent (0.0 per run) and cost about the same as
current ($1.13 vs $1.02). Each wrote its `gaps.json` by hand, and one says why: "the explaining-derivations dispatcher could
not run (shared latexmath library not reachable in this sandbox)."

## The defect

The case scaffolds for explaining-derivations never installed the skill's shared library (`_shared/latexmath`): 64 of 65
scaffolds lack it, unlike every other skill's evals. So `run-explain.py` crashed with an ImportError in every run that
called it:

| protocol | runs calling the script | ImportError |
|---|---|---|
| X3 (lean vs live) | 31 | 31 |
| X4 (pipeline arm) | 16 | 16 |
| X4 (hand arm) | 13 | 13 |
| X5 (steered) | 16 | 16 |

X1 and X2 ran the bare agent only, so they are unaffected. The other skills' evals installed `_shared` (checked: all
scaffolds of comparing, proofreading, reviewing, surveying and bibliography do; verifying-proofs lacks it only in two
environment-check smokes). The process-skill and triggering benches use no script that needs it.

## What it changes

- **X3:** "the pipeline was never used" is withdrawn. The script crashed, and the agents fell back. The reduction verdict
  stands, since both arms had the same broken script.
- **X4:** its "pipeline" arm was a hand-run workflow (the agent dispatched one subagent itself and wrote the ledger by hand).
  Its +1 real gap per run stands for that workflow. The tool's request/assemble path has never been measured.
- **X5:** the steering line was followed in the only way available (a hand-written ledger, no subagent). Its REAL gaps
  (1.81 vs 1.38) say little about the pipeline. The variant also quotes the withdrawn "48 of 48 skipped" claim.
- Corrections are in place, each dated: RESULTS-X3, RESULTS-X4, README, SYNTHESIS, and the measured line in the
  published SKILL.md.

| per run | steered | current |
|---|---|---|
| slip flagged | 16/16 | 16/16 |
| REAL / FALSE other gaps | 1.81 / 0.31 | 1.38 / 0.31 |
| subagents | 0.0 | 0.0 |
| `gaps.json` written (by hand) | 15/16 | 0/16 |
| cost | $1.13 | $1.02 |

## Next

Rerun X4 (pipeline vs hand) with `_shared` installed by the scaffold, so that the tool actually runs. Then decide the
steering on that basis.

Spend: 32 runs ~$34, judge ~$5.
