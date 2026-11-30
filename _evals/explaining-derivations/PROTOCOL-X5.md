# Protocol X5: steer explaining-derivations toward its pipeline by default

Written 2026-11-29, before the variant is built. Chosen by the researcher after X4 (journal `2026-11-29.md`).

## Question

X4: when asked for, the pipeline finds about one more real gap per run (2.81 vs 1.81) at 2.8 times the cost, but agents
skip it by default (0 of 48 runs with the usual prompt in X3 and X4). **Does a SKILL.md rule that makes the pipeline the
default get it used under the usual prompt, and do the extra real gaps follow?** The series has seen prose read and not
executed several times, so this is a real question.

## The variant (branch `explain-default-pipeline`, from main)

SKILL.md gains a short rule near the top of "Run it": for the proof of a numbered result (theorem, lemma, proposition,
corollary), the default is the pipeline (plan, one subagent per claim, assemble with the gap ledger); a hand-written
companion is for an inline derivation of a few lines. The rule also states the cost trade, with X4's numbers. "Load-bearing"
is not used as the trigger, because an agent cannot apply it consistently; "numbered result" it can. Nothing else changes.

## Material and arms

X2's 8 cases (every target is a labelled lemma or proposition), X2's usual prompt (no mention of the pipeline), tools as
X2, 2 runs per arm, same day (32 runs). Arms: `steered` (variant), `current` (main). Judges as X4 (X2's plant judge; the
whole-paper other-gaps judge), and X4's narrowed contamination rule.

## Criteria (pre-registered)

1. **Used:** pipeline used (assemble or `gaps.json`) in ≥ 12 of 16 steered runs.
2. **Guard:** FALSE gaps per run, steered ≤ current + 0.25; plant flagged, steered ≥ current − 1.

Both met: merge. 1 not met: the rule is not executed; report, do not merge. Reported, not scored: REAL gaps per run
(X4 predicts about +1), cost per run (X4 predicts about 2.8x).

## Cost

32 runs; if the steering works, ~16 × $2.9 + 16 × $1.1 ≈ $64; judge ≈ $5.

## Amendment 1 (2026-11-29, variant built, before any run)

- steered = **4abd0f6** (one paragraph at the top of "Run it": the default rule for numbered results, with X4's numbers);
  current = main 7dc46a6. Cases = X4's hand-arm cases (X2's usual prompt; no mention of the pipeline or gaps.json).
- Material `private/x5/`; launcher and scorer `score_x5.py` derived from X4's (same judges, same narrowed contamination rule).
