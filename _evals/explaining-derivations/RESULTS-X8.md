# Results X8: the subagent line, rerun with power

2026-12-05. Protocol: `PROTOCOL-X8.md` (+ amendments 1 and 2). subagent = `explain-subagent-x8` b20d3c7 (main + X7's
paragraph, text unchanged), current = main eb7964c, both with `_shared` from eb7964c (wrong-proof fix + regex cache).
X2's 8 cases x 4 runs per arm, same day (64 runs, no contamination, no timeouts, no case dropped).

## Verdict

**Do not merge. The subagent line finds no more real gaps and more than doubles the false ones, at 1.6x the cost.**
This is X7's result again with twice the runs per arm: X6's subagent advantage was a one-day effect.

| per run (all 32) | subagent line | current |
|---|---|---|
| subagent dispatched | **32/32** | 2/32 |
| slip flagged | 32/32 | 32/32 |
| other gaps REAL | 1.69 | 1.66 |
| other gaps FALSE | **1.19** | 0.53 |
| runs with at least one FALSE gap | 20/32 | 13/32 |
| misstatements | 0.03 | 0.00 |
| PDF built | 32/32 | 32/32 |
| pipeline used (assembled or gaps.json) | 32/32 | 27/32 |
| cost | $2.50 | $1.56 |

Pre-registered criteria: (1) gain REAL 1.69 >= 1.66 + 0.40, **not met**; (2) guard FALSE 1.19 <= 0.53 + 0.25, **not
met**; (3) slip 32 >= 32 - 2, met. REAL and FALSE recomputed from the raw judge files, outside the scorer: same values.
Judge plant flips 0/64; no tie-break was needed.

## Per case (REAL / FALSE, mean of 4 runs)

| case | subagent | current |
|---|---|---|
| x2_d1_a | 3.75 / 0 | 3.00 / 0 |
| x2_d1_b | 2.00 / 0.50 | 1.75 / 0.25 |
| x2_d2_a | 4.75 / 1.50 | 5.00 / 0 |
| x2_d2_b | 2.50 / 0.75 | 1.75 / 0.50 |
| x2_d3_a | 0 / 0.75 | 1.00 / 0 |
| x2_d3_b | 0 / 1.50 | 0.50 / 0.50 |
| x2_d4_a | 0.50 / 2.25 | 0 / 1.50 |
| x2_d4_b | 0 / 2.25 | 0.25 / 1.50 |

The subagent's small REAL edge is on the d1/d2 papers, where both arms find gaps; on d3/d4, where there is little to
find, it adds false gaps. A fresh-context expander that sees less of the paper (definitions, standing assumptions) flags
steps the paper does justify. That is a plausible reading, not a tested one.

## Pooled with X7 (secondary, 48 runs per arm, different `_shared`)

subagent REAL 1.65 / FALSE 1.02; current 1.58 / 0.46. Same direction as X8 alone.

## Incidents

- **Network outage** (amendment 2): 2 current-arm runs on x2_d2_a died at 12:27 on `Can't reach the API server
  (ENOTFOUND)`, $0, no document. By the researcher's decision, an outage counts as unobserved, like a timeout; those 2
  runs were rerun once (19:16-19:22, $3.51) and substituted by the scorer. Decided before any judge output.
- **Usage gate**: the 5 h window reached 60% at 15:08; the gate held batches until 18:08. No effect on results.
- **Tool tracebacks**: the scorer counts 2. Both come from the agent's own heredoc snippets whose command line names
  `run-explain` (an assert in an edit script; a JSON one-liner), not from the tool. The tool's output in the same call
  is intact. Same class as amendment 1.
- **No hang**: x2_d1_b, which hung in all 4 X7 runs, ran in 15-18 min per 4-run batch. The regex cache (eb7964c) is the likely
  cure.

Spend: 64 runs ~$130 (subagent $80, current $50), retry $3.5, dev ~$2, judge ~$6.
