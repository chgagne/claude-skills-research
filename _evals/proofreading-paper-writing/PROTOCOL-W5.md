# Protocol W5: a second pass for defects not yet in the ledger

Written 2026-11-12, before the variant is built and before any W5 run. The researcher chose option 2 after
W4 ("push on what the bare agent still finds") and, after the W4 data rejected my first sketch, chose the
second-pass variant in one interview the same day (journal `2026-11-12.md`). Design otherwise as W4.

## Why

After W4 the published skill (open criterion, merged 78e4580) covers 0.547 of the judged-real defects on
fresh drafts against 0.653 for the bare agent. The gap (111 REAL clusters bare hits and `open` misses) is
broad: 42 mechanics (only 9 deviations from the paper's own conventions), 45 framing, 18 style, 6 flow;
only 11 notation items; 9 rows degraded to comments in 18 runs. 49 of the 111 were found by one bare run of
three, so the bare agent's edge looks like breadth of scanning, partly random. W5 asks: **does a second,
section-by-section pass for defects not yet in the ledger bring the skill to the bare agent's coverage
without more harmful edits?**

## The variant (branch `proofread-pass2`, from `main` 78e4580)

- SKILL.md gains step **2b. Second pass**: after the ledger is written, re-read the paper section by
  section; for each section, append rows for defects not already in the ledger (any level); do not revisit
  existing rows; then gate (step 3) as usual. Nothing else changes.
- **Dev gate:** W4's test drafts 2610.03002 and 2609.04292, 1 run each: the renderer builds, the trace shows
  a second pass over every section, and the run writes more rows than W4's `open` runs on the same draft.
  Not scored; these drafts informed the design.

## Material

The next 6 eligible drafts of W3's screen, same rules (one flattened `.tex`, compiles locally in under 3
minutes, 4,000-12,000 words, no author in the researcher's group, not used in R5, W3 or W4).

## Arms, runs, measures

| arm | what it is |
|---|---|
| `pass2` | proofreading-paper-writing at `proofread-pass2`, frozen when the test cases are built |
| `current` | the published skill (78e4580, open criterion), frozen at the same time |
| `without` | same agent, no skill |

W1's prompt and settings; 6 drafts x 3 arms x 3 runs = **54 runs**, about $140; judges about $10. Gate
0.50/0.80. W4's harness, scorer (arm `open` renamed `pass2`), cluster judge and precision judge (with the
last-complete-answer parser), all arms judged in one session.

## Criteria (W4's)

1. **Coverage:** `pass2` >= `without` - 0.05.
2. **Precision guard:** judged-harmful share, `pass2` <= `without`.

Reported: `pass2` - `current`, agreement, proposals per run by level, rows appended by the second pass,
arm-only REAL clusters, cost (no bar).

| Outcome | What follows |
|---|---|
| both met | merge `proofread-pass2`, measured line in SKILL.md |
| coverage met, guard missed | report, decide with the researcher |
| coverage not met | report, no merge |

## Frozen material

To be added as amendment 1 before the first test run.

## Amendment 1 (2026-11-12 22:19, after two dev gates, before any test run)

- **First variant (affbd29, step 2b in prose) failed the dev gate** (21:05): in both runs the step was read
  and not executed (no re-read, one ledger write, 44 and 49 rows against W4's 40-58 and 47-55). Kept as
  `run/pass2_v1_affbd29`, `run/out_dev_v1`.
- **Researcher's ruling (interview, 21:06): one fresh-eyes subagent per section.** Variant revised to
  **5a11ad7**: `assets/second-pass.py split` writes each section (abstract and top-level sections; appendix
  sections included) and the anchors already in the ledger to `pass2/`; one subagent per section with
  `reference/second-pass-prompt.md`; `second-pass.py merge` refuses until every section has rows or a
  `none` naming what was read, drops repeated anchors, appends with new ids. 106 tests pass. The question
  W5 answers is now "does a fresh-eyes second pass per section reach the bare agent", not whether the
  agent does a second pass when told to.
- **Second dev gate passed** (22:18): 6 and 13 subagents, merge OK (61 and 99 rows), 92 and 117 proposals,
  gate cut 19 and 34, PDF built; **$4.72 and $7.12 per run, 4.1 and 4.8 min**. Projected test cost about
  $185 + judges, under the $250 return point.
- Material hash over 208 files (`private/w5/FROZEN_W5.txt`):
  `021b2287e11e0eedaf977d2dfab483a8f2a779ff940834f147447cc3ae3f4329`; scorer `885e20ccbfe4`.

## Post-hoc control (2026-12-06, committed before computing; step-back review, researcher's decision)

Question: does the second pass beat simply running the bare agent twice, at a similar cost ($4.62 vs $5.42)?
- Union coverage: per test draft, for each of the 3 pairs of bare (`without`) runs, the REAL clusters (CHAR rule, the
  same clusters and cluster verdicts as the W5 score) hit by either run, over the draft's REAL clusters; mean over 18
  pairs. No new runs, no new judging. Code: `private/w5/union_w5.py`.
- Rule: union >= pass2's 0.639 means the second pass is not shown better than paying twice for bare; recommendation
  then: make step 2b opt-in. Union < 0.639: the second pass keeps its place. Reported, not criteria: LINE rule, per draft,
  union of two pass2 runs (same construction, for scale).
- Caveat stated in advance: clusters were built from all 54 runs, so union and single-run coverage share one reference.

## Judge validation by the researcher (2026-12-06, committed before any human label)

- 40 W5 cluster items (CHAR rule), 20 the judge labelled REAL and 20 NOT, seeded sample (20261206), shuffled, shown with
  the judge's own instructions and text, judge label hidden. Key: `private/w5/human_label_key.json`; reader:
  `private/w5/human_agree.py`.
- Reading rule: raw agreement >= 0.80 and Cohen's kappa >= 0.60: the cluster judge is usable, and W3-W5 coverage stands
  as measured. Below either: every coverage headline built on this judge (W3, W4, W5, the post-hoc control) is marked
  "judge disputed" in place. Reported: agreement within the judge's REAL and within its NOT items (the sample is
  balanced; the population is 53% REAL).
- Amendment (2026-12-06, before any usable label): the first packet did not name the skill; the researcher read it as
  derivation explanations and labelled 10 items under that reading (all N; archived, not used). Redrawn: 40 new items,
  same stratification, seed 20261207, the 10 seen items excluded, header naming proofreading-paper-writing and what the
  judge's label feeds. Rule unchanged. An optional "minor" note after a verdict is recorded, not scored.
- Amendment (2026-12-07, researcher's decisions after 20 labels): "unsure" verdicts are excluded from agreement and
  kappa and reported as a count. The coverage packet stops at 20 and is reported as partial: 15 firm, agreement 0.60,
  kappa 0.17, 5 unsure (you R / judge NOT on 5 of the 6 disagreements). Below both bars on half the sample.

## Harm-judge validation (2026-12-07, committed before any label)

The researcher's concern: edits that degrade the text ("better do nothing than degrade it"). W5's precision judge
labels each proposal good / not_defect / bad_fix / meaning_changed; harm = bad_fix + meaning_changed.
- 30 single proposals from W5's test runs, all arms, 10 per judge class (good; not_defect; harmful), seed 20261207,
  shuffled, the judge's own context shown (source lines, quote, replacement, reason), label and arm hidden.
  Packet: `~/Claude/ponctuels/validation-juge/w5-30-propositions.md`; key `private/w5/harm_label_key.json`; reader
  `private/w5/harm_agree.py`.
- Researcher's labels: A (improves), O (neutral or unnecessary), D (degrades, including a changed meaning), or unsure.
- Primary: binary degrades vs not. Judge usable for harm if agreement >= 0.80 and kappa >= 0.60 over firm answers.
- Key secondary: the share of judge-"good" and judge-"not_defect" items the researcher marks D. If high, W5's harm rates
  (0.085 pass2, 0.141 bare) undercount degradation. Reported: 3x3 table, unsure count.
