# Protocol X8: does the subagent help? (X6 vs X7, rerun with power)

Written 2026-12-04, before the dev gate. Chosen by the researcher (interview, journal `2026-12-04.md`).

## Question

X6 (11-30 morning): companions written by the subagent carried more real gaps and fewer false ones (2.25 / 0.38 vs
1.62 / 0.56). X7 (11-30 afternoon, same variant line as below): the line got the subagent dispatched 16/16, but false gaps
rose (0.69 vs 0.31) and the real-gap gain shrank to +0.1. At 16 runs per arm, both differences are the size of the noise.
**With twice the runs, does dispatching the subagent give enough real gaps to justify its 1.5-1.7x cost, without raising
false ones?**

## Arms (frozen in `private/x8/run/FROZEN`)

- `subagent`: branch `explain-subagent-x8` b20d3c7 = main eb7964c + X7's paragraph (f03b93a, text unchanged, so the
  results pool with X7's).
- `current`: main eb7964c.
- Both use the same frozen `_shared` (main eb7964c). This includes the wrong-proof fix (0948965) and the
  declaration-pattern cache (eb7964c: the planner went from 40 s to 10 s on x2_d1_b, output identical, probable cause of
  X7's hangs). X7 ran neither.

## Material

X2's 8 cases (usual prompt, scaffold installs `_shared`, no mention of subagents), **4 runs per arm**, same day, cases
interleaved (subagent then current per case): 64 runs. Opus 5.5, max 100 turns.

**Timeouts (pre-registered):** limit 3600 s (X7: 2400). A timed-out run is rerun once (`launch.sh retry`), and the
rerun takes its place. If the rerun also times out, the case is dropped from **both** arms for every metric, and the
drop is reported.

**Dev gate:** one `subagent` run on x2_d1_b (the case that hung in all 4 X7 runs). Pass: the tool plans with no traceback,
a subagent is dispatched with the request, and the run ends inside the limit. If it hangs: stop, diagnose, amend before
any test run.

## Measurement

As X7: the plant judge (FLAGGED / EXPLAINED / CORRECTED_SILENTLY / OMITTED) and the other-gaps judge, which gets the
whole original paper (REAL / FALSE), Sonnet 5.5, arm hidden behind hashed names. All 64 runs are judged in one batch on
the same day. Contamination rule and traceback check (scoped to `run-explain.py` outputs) as X7.

## Criteria (pre-registered)

Per run, over all runs kept after the timeout rule:

1. **Gain:** REAL gaps, subagent ≥ current + 0.40.
2. **Guard, false gaps:** FALSE gaps, subagent ≤ current + 0.25.
3. **Guard, slip:** slip flagged, subagent ≥ current − 2 (out of 32).

All three met: merge the line. Otherwise do not merge, and drop the branch, keeping a frozen copy. Required to read the
result at all: subagent dispatched in ≥ 24/32 runs (X7: 16/16). Below that, report "line not executed".

Reported, not criteria: cost per run, tool tracebacks (must be 0), PDF built, per-case REAL/FALSE table, and the pooled
X7+X8 numbers (48 runs per arm, same line text, different `_shared`) as a secondary.

## Cost

~32 × $2.2 + 32 × $1.3 ≈ $112; dev ~$5; retries ≤ ~$10; judge ~$8. Total ≈ $135. 7-day usage at launch: 10% (ceiling 80%);
every case runs behind `usage_gate.py --five 0.50 --seven 0.80`.

## Amendment 1 (2026-12-05, dev gate passed, before any test run)

- Dev gate (x2_d1_b, subagent arm, 1 run): 27 turns, 6 min, $1.88, no timeout (X7: 4/4 runs hung at 40 min). The tool
  planned and assembled (`--fragments`, gaps.json, PDF built), with 0 tracebacks in `run-explain.py` outputs. One subagent
  was dispatched with the request. The trace holds three tracebacks from the agent's own snippets (`import sympy`, absent
  from the sandbox; a gaps.json one-liner; an assert in a heredoc), none from the tool. The traceback check stays scoped
  to the tool's outputs, as in X7.

## Amendment 2 (2026-12-05, after the test run, before any scoring or judging)

- Two current-arm runs on x2_d2_a (runs 0 and 1) ended at 12:27 on a network outage: `API Error: Can't reach the API
  server (ENOTFOUND)`, 1 turn, $0, no document. The retry rule covered only timeouts, so they would have scored as zeros
  and handed the subagent arm a gain it did not earn.
- Researcher's decision: an unreachable API is unobserved, like a timeout. The retry and drop rules now apply to both
  (`launch.sh` `timedout`, `score_x8.py` `UNOBSERVED`). Only these 2 runs are rerun (same frozen arm, ~$4); no other run
  in either arm matched. Chosen over rerunning the whole case in both arms (~$20) and over dropping it.
- Decided before any judge output existed; the documents of the other 62 runs had not been read.
