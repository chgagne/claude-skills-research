# Protocol X7: insist on the subagent in explaining-derivations

Written 2026-11-30, before the variant is built. Chosen by the researcher after X6 (journal `2026-11-30.md`).

## Question

X6, with the tool working: under the usual prompt, agents plan and assemble through the tool (13/16) but write the
expansion themselves, never dispatching the subagent (0/16). When the subagent is dispatched, the companion carries
more real gaps and fewer false ones (2.25 vs 1.62 REAL, 0.38 vs 0.56 FALSE), at 1.5x the cost. **Does one SKILL.md line
that insists on dispatching the subagent get it dispatched under the usual prompt, without raising false gaps?**

## The variant (branch `explain-subagent`, from main)

One rule in phase 2 of the workflow ("Dispatch one subagent per theorem"): when the tool has written an expansion request,
hand it to a subagent (the Agent tool, with the request and `reference/subagent-contract.md`), and do not write the
fragment yourself. The point is the expander's fresh context, and X6's numbers are cited. Nothing else changes. The
withdrawn X3/X5 wording is not reintroduced.

## Material and arms

X6's usual-prompt cases (X2's 8 cases, scaffold installs `_shared`), 2 runs per arm, same day (32 runs). Arms: `subagent`
(variant), `current` (main). Judges, contamination rule and traceback check as X6.

**Dev gate:** one variant run on X1's d2_algebra with the usual prompt (X6's dev case without the pipeline sentence). The
trace must show the tool running with no traceback and a subagent dispatched with the request.

## Criteria (pre-registered)

1. **Dispatched:** subagent dispatched in ≥ 12 of 16 variant runs.
2. **Guard:** FALSE gaps per run, subagent ≤ current + 0.25; slip flagged, subagent ≥ current − 1.

Both met: merge. 1 missed: the line is not executed; report, do not merge. Reported: REAL gaps (X6 predicts about
+0.6), cost (about 1.5x), tool tracebacks (must be 0).

## Cost

~16 × $2.4 + 16 × $1.6 ≈ $64; dev ~$5; judge ~$5.

## Amendment 1 (2026-11-30, dev gate passed, before any test run)

- subagent = **f03b93a** (one paragraph after phase 2's text); current = main 1419ef3; `_shared` = X6's frozen copy
  (unchanged since 4ad19f4). Cases = X6's usual-prompt cases (scaffold installs `_shared`; no mention of subagents).
- Dev gate (X1's d2_algebra, usual prompt, $4.37): the tool planned and wrote requests, 2 subagents were dispatched with the
  request, and `--fragments` assembly ran. One traceback in the trace: the agent's own ad-hoc `import sympy` check (sympy
  is absent in the sandbox), not the tool. The tool outputs are clean. The scorer's traceback check is scoped to
  `run-explain.py` outputs.
