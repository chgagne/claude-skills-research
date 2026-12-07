# What the skill evaluations have shown (October to November 2026)

Updated 2026-11-28 to cover everything through T1. This replaces the early-November version, whose proposed
protocol (R2) has since run. Details are in `_evals/README.md`, each skill's `PROTOCOL-*.md` and `RESULTS-*.md`,
and the dated journal in `_evals/journal/`.

## How the skills were measured

Every protocol was written and committed before any run, and every later change to it is a dated amendment. The
material was fresh (papers and bibliographies from after the model's training cutoff, checked with a memory probe),
with either a planted defect, real documented defects, or decision scenarios with a rubric committed before the runs.
Runs went headless on Opus 5.5, with the skill and without it (the "bare" agent: same model, prompt and tools).
Verdicts were judged arm-blind and double-judged with a tie-break, and every "false" or contested verdict was rechecked
against the sources. Since the judge drifts between days, the arms of a comparison now run, and are judged, the same day.

## Results by skill

| Skill | What was measured | Where it stands |
|---|---|---|
| reviewing-paper-sources | Planted and documented inconsistencies (R1): bare ~22/24, skill 19/24 vs bare 20/24 on documented defects. Consistency (R2): no gain. Fixed form + checker (R3): same 12 sections in 18/18 reviews. One row per figure (R5b): figure coverage 0.94 vs 0.62 bare | Form and per-float rows merged; reduced 369 → 185 lines without loss and 9% cheaper (R6) |
| comparing-papers | Planted budget understatements: budget list the agent must answer, **21/24 vs bare 13/24** (p = 0.008 over runs; by case 4 of 8 favour, none against, sign test p = 0.06 one-sided; corrected 2026-12-06), replicated on a second day on the same pairs (23 vs 12, C3). Cost: narrower reviews | Merged (C2). A 7-axis answer table did not widen reviews (C3: real non-plant issues 0 vs bare 0.46/run); closed |
| verifying-bibliography | Planted page shifts: skill = bare = 1.00. Real errors on fresh bibliographies: 0.94 after the given-name check (E2) | Reduced to its script (D4). Main gain: half the bare agent's cost |
| verifying-proofs | Planted single-step errors: skill 8/8 = bare 8/8 (P1) | Reduced without loss (P2). Lean 4 certification by default: certifies real findings, 0 of 23 false findings certified (L5) |
| surveying-literature | Recall on hard missing references, five measurements: +4.6 to +18 over bare, the +15 bar met once (B) and never reproduced; persistent loss on references the bare agent lists from memory | Iterations stopped after B5 |
| proofreading-paper-writing | Coverage of real writing defects on fresh drafts | Fresh-eyes second pass per section, enforced by a script (W5): 0.64 vs bare 0.57 (a non-inferiority bar; lower precision, 0.63 vs 0.70 REAL share; unioned-bare control pending, corrected 2026-12-06), fewer harmful edits (harm judge disputed by researcher labels, kappa -0.09, 2026-12-07; second pass removed), at 2.3x cost |
| explaining-derivations | Planted false steps and absorbed slips: bare flags 38/40 (X1, X2) | Reduced 316 → 184 lines (X3; two bars missed narrowly, merged by decision). Pipeline kept (X6, tool working); insisting on its subagent did not replicate X6's gain (X7), confirmed at 32 runs per arm (X8: same real gaps, false gaps 1.19 vs 0.53); readability no better than bare (RD1: 14.7 vs 13.9 obstacles per document); X3-X5 had run with the script crashing |
| running-cluster-experiments, using-drac-clusters, collaborating-on-research | 16-21 decision scenarios from real incidents and written skill-blind (S1-S4) | Descriptions rewritten (S2), each cut to ~220 lines (S3) |

## What holds across skills

1. **On a single planted defect, the bare agent is usually at ceiling.** Bibliography page shifts, proof steps,
   misquoted numbers, internal inconsistencies, count slips, absorbed slips in a proof being explained: Opus 5.5 finds
   them without a skill. Skills rarely raise detection.

2. **Prose instructions to attend to something new are often read and not executed.** A memory list, an optional Lean
   step, a closure check, a second proofreading pass written as prose, and a checker that the skill named but the agent
   could not find all showed up in traces as read and then not acted on.

3. **A list the agent must answer item by item works, but only when it lists objects in the paper.** One row per
   training budget (C2), per figure and table (R5b), per section for a second pass (W5) all moved results. A form that
   lists generic categories (14 writing categories in W3, 7 comparison axes in C3) was filled honestly with "not
   stated" and changed nothing. The difference is whether the rows point at things the bare agent would not otherwise
   look at.

4. **Most skills can be cut to about half without loss.** Bibliography (D4), proofs (P2), proofreading (W2), reviewing
   (R6), explaining (X3) and the three process skills (S3), with cases and history moved word for word to
   `reference/`. The measurable value sat in the scripts, forms and lab-specific rules, not in the narrative. (Line
   counts overstate the cut when wrapped lines are joined: S3 was 57-70% of the bytes, not half.)

5. **Whether a skill loads decides more than what it says.** The process skills loaded in 22 of 48 runs until their
   descriptions named situations rather than a domain. Then 34 of 48, and the costliest miss (syncing a fix that
   changes what the arms compare, without asking) went from 0/3 to 3/3 (S2). The research skills already load well:
   78 of 84 runs with all seven installed together, no confusions, no false loads (T1).

6. **Where a skill helps most, the bare agent lacks a convention, not competence.** The clearest decision effects are
   this lab's own rules: ask before changing what is compared, chunk jobs under 24 h, project paths that differ between
   clusters. General good practice the bare agent already follows.

7. **Skills have costs.** Narrower comparison reviews (C2). Higher cost per run for the review and proofreading forms.
   A collaboration skill's own conventions ("UNVERIFIED" for unchecked state, decisions filed in CLAUDE.md) losing
   points on a rubric written without them (S1-S3, scenario b8).

## How not to fool ourselves (method lessons)

- **The series' p-values treat runs (or references) as independent** (noted 2026-12-06, step-back). Runs on the same case are correlated, so the case is the unit that generalises: C2's p = 0.008 over runs is a sign test p = 0.06 by case (4 of 8 favour, none against); C3 replicated on the same pairs; surveying-literature's McNemar values pool references within drafts. Per-case tests were not recomputed for surveying.
- **Single-day effects at 3-16 runs per arm do not reliably replicate** (also X6 → X7 → X8: the subagent's +0.6 real gaps and fewer false ones reversed the next day, and X8 at 32 runs per arm sided with X7). S1's 24 h-chunk effect (3/3 vs 0/3) and
  S3's stuck-rsync regression (6/12 vs 11/12, consistent within a day) both vanished on a fresh same-day rerun. Rerun
  before changing any text for one scenario.
- **The judge drifts between days** (W3, B5, R6): same prompts, different counts. Re-judge the reference arm the same day.
- **Judges without full context are wrong in predictable places**: X3's false-gap judge never saw the paper's
  definitions and marked three correct findings false. Two adjudication batches contradicted each other on
  near-identical issues (C3).
- **Check every "refuted" or "false" before relaying it**, and recompute every headline before spending on it. Both
  caught errors in this series, including two of our own written claims (corrected in place, dated).

## Open questions

1. explaining-derivations pipeline: **kept, measured with the tool working (X6, 2026-11-30).** Agents use the tool by default (13/16) but write the expansion themselves; dispatching the fresh-context subagent adds +0.6 real gaps (2.25 vs 1.62) with fewer false ones (0.38 vs 0.56) at 1.5x cost. A SKILL.md line insisting on the subagent was executed (16/16) but raised false gaps (0.69 vs 0.31) with little real-gap gain (X7): X6's subagent advantage did not replicate; not merged. X8 (2026-12-05, 32 runs per arm, gain + guard rule) confirmed it: REAL 1.69 vs 1.66, FALSE 1.19 vs 0.53, 1.6x cost; the subagent line is closed. Readability, the skill's stated purpose, measured by a stand-in reader on existing documents (RD1, 2026-12-06): no gain over bare (14.7 vs 13.9 obstacles per document, lower in 3/8 cases); what the skill adds is the gap ledger. (X3-X5 ran with the script crashing, found 2026-11-29.)
2. surveying-literature: the loss on references the bare agent lists from memory is unsolved.
3. ~~The readability of explaining-derivations' companions, its actual purpose, is unmeasured.~~ *Measured 2026-12-06 (RD1): no gain over bare with a model reader (14.7 vs 13.9 obstacles per document); not blind, 32 vs 16 documents, so "no large gain" rather than "no gain".*
4. ~~collaborating-on-research conventions~~: settled in S5 (2026-11-28): unchecked state is recorded as last observed with a first check, decisions are also listed in STATUS.md; b8 6/6 vs 4/6, neighbours unchanged.
