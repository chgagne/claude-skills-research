# Results W5: a fresh-eyes second pass, one subagent per section

Protocol: `PROTOCOL-W5.md` (2146387; amendment 1 89b6ae0, frozen material hash 021b2287). 54 runs,
2026-11-12 22:19 to 2026-11-13 12:18 at the standing 0.50/0.80 gate, none failed, every final message
carried a parsable JSON block. All arms judged in one session (2026-11-13). Scoring:
`private/w5/score_w5.py score` (sha256 prefix 885e20ccbfe4).

## Verdict

> **Judge disputed (2026-12-07).** The harm judge (good / not_defect / bad_fix / meaning_changed) was checked against
> the researcher's blind labels on 30 W5 proposals: degrades-vs-not agreement 0.59, kappa -0.09 (22 firm, 8 unsure);
> of 10 proposals it called harmful, the researcher found 8 improve the text and none degrade. Every judged-harm figure
> below is disputed. Coverage figures stand, only partially checked (RESULTS-W5).


**Both criteria met.** With a second pass by one fresh subagent per section, the skill covers 0.639 of the
judged-real writing defects against 0.567 for the bare agent (bar: at least bare - 0.05) and 0.453 for the
published skill, with the lowest judged-harm share of the three arms (0.085 vs 0.141 bare). It costs 2.3x the
bare agent per run ($5.42 vs $2.31).

> **Correction (2026-12-06, step-back review).** The coverage criterion was non-inferiority (pass2 >= bare - 0.05), and
> coverage is measured against a pool of the arms' own proposals, so the arm that proposes most gains by construction. Per
> proposal, pass2 is less precise (REAL share 0.63 vs 0.70). Read as: non-inferior to bare, higher coverage, lower
> precision, fewer harmful edits, 2.3x cost. Whether it beats a bare agent run twice and unioned (about the same cost) is
> untested; that control is scheduled (journal 2026-12-06).

## Arms

| arm | what it is |
|---|---|
| pass2 | the published skill (open criterion) + step 2b: `second-pass.py split`, one subagent per section with `reference/second-pass-prompt.md`, `second-pass.py merge` (refuses until every section answers); branch `proofread-pass2` 5a11ad7 |
| current | the published skill (open criterion, 78e4580) |
| without | same agent, same prompt and tools, no skill |

## Results, 6 new fresh post-cutoff drafts x 3 runs per arm

| measure | pass2 | current | without | criterion |
|---|---|---|---|---|
| coverage of judged-REAL clusters (character overlap) | **0.639** | 0.453 | 0.567 | pass2 >= without - 0.05: **+0.072, met** (pass2 higher on 5/6 drafts) |
| judged harmful share, 15 sampled per run | **0.085** (23/270) | 0.107 (29/270) | 0.141 (38/270) | pass2 <= without: **met** |
| pass2 - current, coverage | +0.187 (6/6 drafts) | | | reported |
| coverage, line rule | 0.775 | 0.591 | 0.661 | reported |
| agreement across runs, line / character rule | 0.857 / 0.677 | 0.842 / 0.725 | 0.854 / 0.746 | reported |
| REAL clusters hit by this arm only | 84 | 12 | 57 | reported |
| proposals per run | 98.0 | 61.6 | 75.8 | |
| share of located proposals in a REAL cluster | 0.633 | 0.703 | 0.697 | |
| REAL hits per run | 62.0 | 43.3 | 52.8 | |
| per run: mechanics / style / flow / framing | 32.7 / 43.9 / 3.8 / 17.6 | 25.4 / 19.8 / 3.1 / 13.3 | 30.8 / 19.8 / 7.0 / 18.2 | |
| cost per run | **$5.42** | $2.19 | $2.31 | no bar |

Reference set (character rule): 526 of 988 clusters judged REAL.

## Compliance

The fan-out ran in **16 of 18** `pass2` runs (5 to 13 subagents, 25 to 103 rows merged). Two runs
(2608.06407 run 1, 2609.01788 run 0) never ran `split` and went from the first ledger straight to rendering;
nothing stops that, since only `merge` enforces the fan-out and the renderer does not check for it. Their
coverage (0.51, 0.55) is at the `current` level. They are scored as part of the arm, as the protocol says.

## Reading

- **A second reading by fresh context closes the gap and passes the bare agent.** The prose instruction to
  re-read was not executed (first dev gate); the same intent, made structural (a script that splits, a
  merge that refuses), was executed in 16/18 runs and added 25-103 rows each.
- **The extra rows are mostly real, and not harmful.** Per row the second pass is a little less precise
  (REAL share 0.63 vs 0.70), but it lands more real defects per run (62 vs 53 bare), and the precision judge
  finds the fewest harmful edits in this arm. Style rows double (44 vs 20 per run).
- **Stability is not better:** line-rule agreement 0.857 vs 0.854 bare; character-rule agreement is lower
  (0.677 vs 0.746), as expected when each run adds many rows the others do not.
- **The price is 2.3x the bare agent.** The skill was cheaper than bare before W5; it is now the most thorough
  and most expensive arm.
- Bare coverage on these drafts (0.567) is lower than on W3's and W4's (0.684, 0.653); `current` is stable
  (0.438, 0.435, 0.453). Coverage is relative to each protocol's pooled reference set, so cross-protocol
  values are not comparable in level, only within a protocol.

## Caveats

- Coverage is relative to the pooled reference set; the arm proposing most hits most of it by construction.
  REAL hits per run and the arm-only counts are reported beside it.
- No judge test-retest in W5 (W3: 0.80 on 80 clusters).
- 6 drafts; direction by draft only.

## Outcome

Outcome row "both met": merge `proofread-pass2` with a measured line. Held for the researcher's go-ahead,
because of the 2.3x cost and the 2/18 runs that skipped the fan-out (both are decisions about the
published skill, not about the measurement).

## Post-hoc control: two bare runs unioned (2026-12-06, rule committed first, 6fd3bb7)

**The second pass is not shown better than running the bare agent twice.** Union of two bare runs covers 0.669 of the
judged-real clusters against 0.639 for one pass2 run (CHAR rule; LINE: 0.756 vs 0.775), and is higher in 5 of 6 drafts,
at a lower cost ($4.62 vs $5.42). Single-run values reproduce the W5 score exactly (0.639, 0.567).

| CHAR coverage per draft | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| pass2, one run | 0.660 | 0.632 | 0.667 | 0.671 | 0.650 | 0.557 |
| bare, union of two | 0.667 | 0.694 | 0.742 | 0.426 | 0.673 | 0.813 |

What pass2 keeps: fewer judged-harmful edits (0.085 vs 0.141 per proposal; a union of bare runs keeps bare's rate) and
one ledger instead of two to merge. Pre-registered recommendation: make step 2b opt-in (researcher's decision pending).
Same clusters for every number here; the cluster judge itself is unvalidated (human labels scheduled).

## Human checks of the judges (2026-12-06/07, rules committed first)

- **Coverage judge, partial:** the first 20 of 40 places (redrawn after a misread first packet): 15 firm, agreement 0.60,
  kappa 0.17, 5 unsure (missing context); in 5 of 6 disagreements the researcher saw a defect the judge did not.
  Stopped at 20 by the researcher's decision; below both bars on half the sample. Coverage figures stand as "partially
  checked".
- **Harm judge, disputed:** 30 single proposals, 10 per judge class: degrades-vs-not agreement 0.59, kappa -0.09 (22
  firm, 8 unsure). Researcher's table (A improves / O neutral / D degrades) against the judge's good / not_defect /
  harmful: A 6/3/8, O 1/3/0, D 1/0/0. Of the judge's 10 "harmful", 8 improve the text, 2 unsure. Population-weighted
  over W5's 810 proposals, the researcher's labels give about 0.68 improve, 0.26 neutral, 0.06 degrade (22 answers,
  all arms; indicative).
- **Decision (researcher, 2026-12-07):** keep the single-pass skill, remove step 2b and its scripts (no validated gain,
  2.3x cost); mark harm claims disputed (W4, W5); coverage left as partially checked.
