# Protocol X6: X4 rerun with the pipeline tool working

Written 2026-11-29, before any case or run. Asked for by the researcher after X5 exposed the harness defect
(journal `2026-11-29.md`).

## Question

X3-X5 ran with `run-explain.py` crashing (the scaffolds never installed `_shared`). X4's "pipeline" arm was therefore a
hand-run workflow. **With the tool actually running, is the pipeline's companion worse than a hand-written one?** Same
question and same rule as X4.

## Design (as X4, except the scaffold)

- X2's 8 cases, two arms, same day, 2 runs each (32 runs): `pipeline` (X4's pipeline prompt) and `hand` (X2's usual
  prompt). The skill (main, frozen in amendment 1) is installed in both arms.
- **The scaffold installs a frozen `_shared`** into the sandbox's `~/.claude/skills/_shared`, as every other skill's evals
  do.
- Judges as X4: X2's plant judge, and the whole-paper other-gaps judge. X4's narrowed contamination rule.

## Dev gate (before any test run)

1. **Local smoke:** `run-explain.py --plan-only` on a case paper, with `HOME` pointed at a scratch folder that holds only
   the frozen `_shared`, prints a plan with no traceback.
2. **Sandbox smoke:** one pipeline-arm run on X1's `d2_algebra` (not a test case). The trace must show `run-explain.py`
   running with no traceback, a subagent dispatched, an assemble call (`--fragments`) that completes, and the tool's
   `gaps.json` in the captured files.

The gate fails if any of these is missing. Then fix and repeat, and only then run the test.

## Rule (pre-registered, X4's)

Drop the pipeline (its text to `reference/`) if FALSE gaps per run, pipeline > hand + 0.25, or plant flagged,
pipeline < hand − 1 (of 16). Otherwise keep. **Validity:** the tool must have run to assembly with no traceback in at
least 12 of the 16 pipeline-arm runs, otherwise the test is reported as not measuring the tool. Every run's tool output
is checked for tracebacks before scoring (the X5 lesson).

## Cost

Dev ~$4; test 32 runs ≈ $50-80; judge ≈ $5.
