# Skill evaluations: journal

With/without measurements of the research skills, SkillsBench-style: the same task run by the
bare agent, by the agent with the skill, and by the agent with a skill it wrote for itself,
each protocol committed before its first scored run. Last updated 2026-12-06 (RD1 scored: no readability gain). Dated session
entries (the reasoning behind each step) are in `journal/`, from 2026-10-23.

## Purpose and stopping rule (researcher's decision, 2026-12-06)

**Purpose.** Decide, per skill, whether it earns its place against the bare agent on the current default model: by
detection, by this lab's conventions, or by cost. Cut what does not.

**Stopping rule.** A skill closes once its decision is written below. It reopens only when the default model changes or
a real-use failure is logged (usage log: `~/.claude/skills-usage.log`, local, not in this repo). No SKILL.md wording
experiment without a logged failure behind it.

## Closing decisions (2026-12-06, after the step-back)

| Skill | Decision | What it earns |
|---|---|---|
| comparing-papers | keep | budget list: 21/24 vs bare 13/24 (C2), gain on 4 of 8 cases, none against |
| verifying-bibliography | keep | same recall as bare at about half the cost (E, E2) |
| reviewing-paper-sources | keep | fixed form and per-figure rows (coverage 0.94 vs 0.62, R5b); convention, not detection (R1) |
| verifying-proofs | keep, Lean as an opt-in tool | detection = bare (P1); Lean certifies, 0/23 false findings certified (L5) |
| 3 process skills | keep | lab conventions (S1-S5); collaborating updated from a project record 2026-12-07, tie on new scenarios (S6); step-back, ambition, taste, model-agnostic 2026-12-08 (S7: step-back 6/6 vs 0/6) |
| explaining-derivations | thin template | gap ledger and the no-manufactured-justification guard; bare at ceiling on slips, no readability gain (X1-X8, RD1); pipeline optional |
| surveying-literature | explicit opt-in | +6 to +9 on hard references at 2.6x cost, loses memory-reachable recall (B-series) |
| proofreading-paper-writing | keep single pass, second pass removed (2026-12-07) | edits mostly improve the text by the researcher's labels (~0.68 improve, ~0.06 degrade); no gain over bare shown; second pass no better than two bare runs at 2.3x; harm judge disputed (kappa -0.09), coverage judge partially checked (0.60) |

## State

| Skill | Protocol | Material | Result |
|---|---|---|---|
| verifying-bibliography | stage 1 (`verifying-bibliography/PROTOCOL.md`) | 4 bibs, famous papers | ceiling in every arm: memory suffices |
| verifying-bibliography | long-tail (`longtail/PROTOCOL.md`) | 6 bibs, 17 defects after a memory filter | skill 1.00, bare 0.98, self 0.94; **both earlier runs measured instructions only** (scripts could not run in the sandbox; dated notices in both RESULTS) |
| verifying-bibliography | C (`longtail/PROTOCOL-C.md`) | same 6 bibs, scripts working | ceiling in every arm (1.00, 0 FP): the cases no longer discriminate |
| verifying-bibliography | D (`hard/PROTOCOL-D.md`, amendment 1; `hard/RESULTS-D.md`) | 6 real bibliographies (3 long, 3 identifier-poor), 364 entries, 13 page shifts after the memory filter | planted recall skill 1.00, bare 1.00, self 0.52 (5 of 12 runs timed out; completed runs 1.00): **criterion not met, bare at ceiling**. Secondary: on 70 natural errors in the sources (adjudicated arm-blind) skill 0.86 vs bare 0.77 (18 vs 5), same false positives (0.027) |
| verifying-bibliography | D2-D4 (`hard/PROTOCOL-D2..D4.md`) | D's six cases, reduced SKILL.md vs the full skill's D results | D2 (71 lines): planted 22/26, fail; D3 (follow-up of title-only entries restored): 26/26 but $1.77/run, fail; **D4 (follow-up as one scripted Crossref/DBLP pass): 26/26, 11 FP, natural 0.88, $1.04/run, all criteria met; reduction merged** (tuned on the same cases) |
| verifying-bibliography | E (`fresh/PROTOCOL-E.md`, `fresh/RESULTS-E.md`) | 6 fresh bibliographies, no plants; 18 confirmed natural errors | reduced 0.83, full 0.89, bare 0.86 recall; FP 8 / 7 / 12 entries; cost $1.06 / $0.98 / $1.98. **Criterion 1 missed by one hit**; reduction kept (researcher, 2026-10-24); given-name check raised to MAJOR afterwards, unmeasured |
| verifying-bibliography | E2 (`fresh/PROTOCOL-E2.md`, `fresh/RESULTS-E2.md`) | E's six bibliographies, reduced skill with `author-given-name` at `MAJOR` (5ee826d) | recall 34/36 = 0.94 (E reduced 0.83), 3 FP entries (8), Trewartha 2/2 (0/2), $0.99/run; change holds. Script defect found (Ł not folded), fixed in `_shared` textnorm |
| verifying-proofs | P1 (`verifying-proofs/PROTOCOL-P1.md`, amendments 1-4; `RESULTS-P1.md`) | fresh math.OC/stat.ML papers, one planted single-step error; calibration 46 bare runs, test 4 dropped-hypothesis cases | bare caught inequality 8/8 and algebra 6/8 even tightened; test skill 8/8 = bare 8/8 (**criterion not met**), other flags 1.25 vs 1.63 per run, all 20 sampled were real slips of the original paper |
| verifying-proofs | P2 (`PROTOCOL-P2.md`, `RESULTS-P2.md`) | P1's 4 test cases, reduced SKILL.md (86 lines) | reduced 8/8, 1.12 other flags, $1.68/run vs full 8/8, 1.25, $1.89: **all criteria met; reduction merged** |
| verifying-proofs | probe L1 (`PROBE-L1.md`, `RESULTS-L1.md`) | the 2 dev hypothesis plants the bare agent missed | Lean 4 + Mathlib: one refutation certified (15 min), one original lemma certified (25 min); exposed a flawed P1 plant (correction in RESULTS-P1) |
| verifying-proofs | L2-L3 (`PROTOCOL-L2.md`, `PROTOCOL-L3.md`, `RESULTS-L2-stage1.md`, `RESULTS-L2-stage2.md`, `RESULTS-L3.md`) | 12 sampled real-paper findings; 3 documented-defect papers | Lean certifies 9/11 real findings, refutes the false one; optional step used 0/6, default 3/3 with 7/7 clean certificates (6 faithful) at +17% cost; **merged as default**. *Corrected 2026-10-26:* documented defects found 4/6 per arm in stage 2 and 2/3 in L3 (0801.4243's span hits were a typo, not the defect) |
| verifying-proofs | L4 (`PROTOCOL-L4.md`, `RESULTS-L4.md`) | L3's 3 papers + one long paper (2608.28582), branch `lean-hyp` (missing assumptions certifiable) | documented defect certified 1/3 (was 0/3), found 2/3; 7/7 certificates CLEAN, none unfaithful; $0.84/run (+12%); long paper 10 min, $3.30, 2 certificates; merge pending |
| verifying-proofs | L5 (`PROTOCOL-L5.md`, amendment 1; `RESULTS-L5-stage1.md`, `RESULTS-L5-stage2.md`) | 15 planted false findings (correct steps, plausible wrong flags) + 5 real, one finding per run | **0/15 false findings certified** (95% bound ~18%), verdicts 20/20; stage 3 (`RESULTS-L5-stage3.md`): 8 subtle plants, all rejected, 0/23 overall (bound ~12%), the wrong-verdict path still untested; real certified in Lean 3/5; skill loaded 6/10 with a neutral prompt, 10/10 when named; $5.66 total |
| verifying-proofs | L7 (`PROTOCOL-L7.md`, `RESULTS-L7.md`) | closure-check line (branch `proofs-closure`); 0801.4243 x2, regression on 2505/1905 | target **0/2** (0/10 overall): the line was read in every run and never applied; regression held except extra real flags on 1905; not merged |
| verifying-proofs | L8 (`PROTOCOL-L8.md`, `RESULTS-L8.md`) | live skill on the two unrun documented-defect papers, 1 run each | 1101.2597 documented eq3 defect **missed**: the run trusted eq3 and certified its downstream adjoint inconsistencies (true, faithful; wrong locus); 0907.0453 5/5 flags real, Thm 2 averaging gap the likely withdrawn error; no wrong verdict, $1.13 |
| comparing-papers | C1 (`comparing-papers/PROTOCOL-C1.md`, amendments 1-5; `RESULTS-C1.md`) | planted discrepancies in 12 fresh drafts vs post-cutoff competitors; calibration 48 bare runs, test 6 scale pairs x 3 runs | calibration: quote 8/8, seeds 5/8 caught by the bare agent even when subtle; scale in other units 3/6 kept. Test skill 14/18 vs bare 11/18 (**+16.7, direction only, p=0.375**); false issues 0.06 vs 0.17 per run (secondary met); the script's scale extractor computed nothing; C2 follows |
| comparing-papers | C2 (`comparing-papers/PROTOCOL-C2.md`, `RESULTS-C2.md`) | budget extractor (branch `compare-budgets`) on 8 fresh scale pairs from a resumed screen; fixed vs current vs bare, 3 runs | **fixed 21/24 vs bare 13/24 (+33.3, p=0.008), current 16/24**; false issues 0.04 vs 0.12; cost 0.93x; extractor listed the plant in 5/8; narrower reviews (0.25 other real issues per run vs 0.58 bare); **merged**; *corrected 2026-12-06: by case the gain is 4 of 8 cases, none against (sign test p = 0.06 one-sided)* |
| comparing-papers | C3 (`comparing-papers/PROTOCOL-C3.md`, `RESULTS-C3.md`) | axis answer table + checker (branch `compare-axes` 6874764) vs C2 skill vs bare, same day, C2's 8 pairs x 3 | other real issues 0.38 vs 0.29 vs bare 0.88; **not about the plant: 0 / 0 / 0.46**; recall 22 / 23 / 12 (C2 replicates on the same 8 pairs, p=0.002 over runs; not a new case sample, noted 2026-12-06): **primary not met, not merged**. Table filled with "not stated"; bare's extra findings are claims the draft makes about the competitor, not on any generic axis (W3 lesson) |
| reviewing-paper-sources | R1 (`reviewing-paper-sources/PROTOCOL-R1.md`, amendments 1-2; `RESULTS-R1.md`) | 4 disguised drafts, 12 planted internal inconsistencies (prose vs table, claim vs far table, gap inside reported spread), no web tools | calibration only: **bare agent ~22/24 by content** (located 19/24); tightened round not buildable (3 valid plants, all prose); closed, no test; stage 3 (documented defects) next |
| reviewing-paper-sources | R2 (`reviewing-paper-sources/PROTOCOL-R2.md`, `RESULTS-R2.md`) | 6 unplanted drafts x 4 runs, skill vs without: consistency across runs | finding agreement 0.66 = 0.66, coverage SD equal (at judge-noise level): **primary not met**; guard met (7/7 real errors in every run, both arms); same verdict in all 48 runs; skill raises coverage 0.81 -> 0.89 at 1.22x cost; skill reviews vary *more* in structure (heading Jaccard 0.21 vs 0.31): template is advisory. R3 (fixed form) next |
| reviewing-paper-sources | R3 (`reviewing-paper-sources/PROTOCOL-R3.md`, `RESULTS-R3.md`) | fixed review form + 14-row checklist + `check-review-form.py`; 6 drafts x 3 runs x {form, current, without} | **same twelve sections in all runs (6/6 drafts, checker OK 18/18; 0/18 otherwise)**; coverage 0.90 vs 0.86 / 0.85 (bar 'without + 0.05' missed by 0.002); guard 0.96 = without; cost 1.15x current; findings and verdict unchanged. **Merged** |
| reviewing-paper-sources | R1 stage 3 (`reviewing-paper-sources/PROTOCOL-R1-stage3.md`, `RESULTS-R1-stage3.md`) | 8 post-cutoff arXiv v1 papers whose v2 fixed an internal inconsistency, 12 documented defects; skill (R3 form) vs bare x 2 runs; probe | skill 19/24 vs bare 20/24, identical on 7/8 papers: **no difference**; both miss the same 2 bare-count slips; skill 1.57x cost |
| reviewing-paper-sources | R4 (`reviewing-paper-sources/PROTOCOL-R4.md`, `RESULTS-R4.md`) | 8 planted count slips (count vs its list; count vs another count) in 8 fresh disguised drafts; bare calibration | bare 16/16: **stopped at calibration**, count-claim check not built; stage-3 misses were not a type weakness |
| reviewing-paper-sources | R5 (`reviewing-paper-sources/PROTOCOL-R5.md`, `RESULTS-R5.md`) | figure inventory + one §6 row per float; 6 post-cutoff arXiv papers with figure files (96 floats); candidate / current / bare x 3 | figure coverage 0.897 vs 0.779 vs 0.617 (**+0.118, bar +0.15 not met**); stability 0.880 vs 0.813 (met); FALSE-findings bar missed by all arms; no merge; gain comes from the form row, not the script |
| reviewing-paper-sources | R5b (`reviewing-paper-sources/PROTOCOL-R5b.md`, `RESULTS-R5b.md`) | script-free figure form (checker lists floats, one §6 row each) vs R5 candidate, same 6 papers x 3 | coverage 0.944 vs 0.897 (current 0.779), stability 0.900 vs 0.880: non-inferior; cost $1.90 vs $1.85 (**cost bar missed by $0.05**); merge pending the researcher |
| reviewing-paper-sources | R6 (`reviewing-paper-sources/PROTOCOL-R6.md`, `RESULTS-R6.md`) | SKILL.md 369 -> 185 lines (cut text moved to `reference/`), R5 papers x 3 + R1 stage 3 papers x 2; reference runs re-judged the same day | figure coverage 0.952 vs 0.901, Jaccard 0.916 vs 0.849, 14-item 0.937 vs 0.944, documented defects 21/24 (old skill 20, bare 21), $1.73 vs $1.90: **all six criteria met; reduction merged**. Re-judge drift on live figure coverage 0.944 -> 0.901 (judge noise level) |
| proofreading-paper-writing | W1 (`proofreading-paper-writing/PROTOCOL-W1.md`, `RESULTS-W1.md`) | 6 drafts, 29 planted writing defects, 3 runs x {skill, without}, deliverable prompt, no profiles/calibration | recall 0.94 vs 0.85 (**+0.09, not met**; gain only on intensifiers 0.94 vs 0.39); run-to-run agreement 0.82 vs 0.85 (**not met**); harm guard met; fewer proposals (70 vs 94), fewer judged harmful (10 vs 23 of 270), $2.60 vs $3.03 |
| proofreading-paper-writing | W2 (`proofreading-paper-writing/PROTOCOL-W2.md`, `RESULTS-W2.md`) | W1's 6 planted drafts, reduced single-pass SKILL.md vs W1's full skill arm, 3 runs | recall 0.93 vs 0.94, intensifier 15/18 (bar 15), agreement 0.84 vs 0.82, harmful 14 vs 10 of 270 (bar 15), $2.62 vs $2.60: **all bars met (two at the edge); reduction merged** |
| proofreading-paper-writing | W3 (`proofreading-paper-writing/PROTOCOL-W3.md`, amendments 1-2; `RESULTS-W3.md`) | 14-category checklist form + `check-writing-form.py` (branch `proofread-form` 5bfea40); 6 fresh post-cutoff drafts x {form, current, without} x 3, W1's planted drafts as guard | coverage of judged-real defects 0.450 vs current 0.438 (**+0.013, not met**), agreement 0.824 vs 0.800 (**+0.024, not met**); form filled 35/36; **bare 0.684, higher on 6/6 drafts** (81 vs 54 proposals, same real share): the skill writes fewer rows, not cut by its gate; guard recall 0.966, harm 27/270 over the bar of 15 but the judge drifted (W2's own prompts 14 -> 30); not merged |
| proofreading-paper-writing | W4 (`proofreading-paper-writing/PROTOCOL-W4.md`, amendment 1; `RESULTS-W4.md`) | open defect criterion in place of 'no rule, no row' (branch `proofread-open` 9aeeff2); 6 new fresh drafts x {open, current, without} x 3 | coverage open 0.547, current 0.435, bare 0.653: **open >= bare - 0.05 not met (-0.106)**; harmful share 0.081 vs bare 0.093 (met; *harm judge disputed 2026-12-07*); open +0.112 over current, same harm; remaining gap mechanics and notation (29 vs 42, 3 vs 12 per run); **merged anyway on the researcher's decision** (78e4580), measured line W3+W4 |
| proofreading-paper-writing | W5 (`proofreading-paper-writing/PROTOCOL-W5.md`, amendment 1; `RESULTS-W5.md`) | second pass by one fresh subagent per section, enforced by `second-pass.py merge` (branch `proofread-pass2` 5a11ad7; the prose-only version failed its dev gate) vs merged open-criterion skill vs bare; 6 new fresh drafts x 3 | **both criteria met**: coverage 0.639 vs bare 0.567 vs current 0.453 (5/6 and 6/6 drafts); harmful 0.085 vs 0.141 bare (*harm judge disputed 2026-12-07, kappa -0.09 vs researcher labels*); **cost $5.42 vs $2.31 bare (2.3x)**; fan-out ran in 16/18 runs; **merged** (889833e) with a render guard added after W5 (unmeasured) on the researcher's decision. *Corrected 2026-12-06: the coverage bar was non-inferiority; precision is lower (0.63 vs 0.70); not shown to beat a bare agent run twice and unioned (control pending)* |
| explaining-derivations | X1 (`explaining-derivations/PROTOCOL-X1.md`, `RESULTS-X1.md`) | P1's planted false steps in 4 post-cutoff papers; neutral "explain this proof" prompt, no mention of errors; bare-only calibration | bare flagged 22/22 original and 18/20 valid tightened plants: **every type above the 0.70 bar, stopped before test**; skill not run. New failure: silent correction (d1_algebra_t 2/2). Exclusion error corrected in place (amendment 2) |
| explaining-derivations | X2 (`explaining-derivations/PROTOCOL-X2.md`, `RESULTS-X2.md`) | 8 absorbed slips (harmless wrong constant/exponent) in P1's 4 dev papers; neutral explain prompt; located-flag hit rule; bare-only calibration | bare flagged 16/16 at the step: **above the 0.70 bar, stopped before test**; X1's silent correction did not reproduce (X1+X2: 38/40 valid plants flagged) |
| explaining-derivations | X3 (`explaining-derivations/PROTOCOL-X3.md`, `RESULTS-X3.md`) | SKILL.md 316 -> 180 lines (history moved to `reference/`), lean vs live same day, X2's 8 cases x 2 | flagged 16/16 both, PDF 16/16 both, REAL gaps 2.06 vs 1.69; FALSE gaps 0.44 vs 0.25 (bar 0.38) and $1.23 vs $1.21: **two criteria missed narrowly; merged on the researcher's decision** (10eb99d). FALSE labels noisy (judge lacks the paper; 3 judge errors found). Pipeline never used (plan-only, no dispatch) in 32/32 runs; *corrected 2026-11-29: the script crashed (no `_shared` in the scaffold), see X5* |
| process skills (3) | S1 (`process-skills/PROTOCOL-S1.md`, `RESULTS-S1.md`) | 16 decision scenarios (8 real incidents, 8 skill-blind), target skill vs bare x 3, text answers judged against pre-committed rubrics; no bar | 38/48 vs 35/48 (+0.06); running-cluster-experiments 18/18 vs 14/18 (the 24 h chunk rule: 3/3 vs 0/3; *corrected 2026-11-23: not replicated in S2, pooled 6/9 vs 1/6*); collaborating 10/15 vs 12/15; **skills loaded in 21/48 runs, using-drac-clusters 1/15** (generic cluster names); r5 sync-before-asking failed 6/6, skill never loaded |
| process skills (3) | S2 (`process-skills/PROTOCOL-S2.md`, `RESULTS-S2.md`) | rewritten descriptions (collaborating, drac) vs old vs bare, same day, S1's 16 scenarios + 5 drac with real names | load 34/48 vs 22/48 (collaborating 14 vs 8 /15, drac 9 vs 2 /15); pass 39 / 35 / bare 38; **r5 sync-before-asking 3/3 vs 0/3 vs 0/3**; real names: old drac loads 12/15 (generic 2/15); skill-blind half favours bare (21 vs 16/24, convention clashes on b8): **rule met, merged** (b88d403) |
| process skills (3) | S3 (`process-skills/PROTOCOL-S3.md`, `RESULTS-S3.md`) | each SKILL.md cut to ~220 lines (57-70% of bytes), cases moved to `reference/`; lean vs live same day, 21 scenarios x 3 | pass 52 vs 57 /63 (bar 54): **criterion 1 missed**; load 55 vs 53, r5 3/3 both, cost $0.153 vs $0.175 met; losses one run each on 7 scenarios; **rerun to 6 runs per arm (amendment 2): pooled 105 vs 111/126, all criteria met, merged** (d40a569); r8 stuck-rsync 6/12 vs 11/12 in drac, flagged; *did not reproduce in S4 (12/12), 2026-11-28* |
| process skills (3) | S4 (`process-skills/PROTOCOL-S4.md`, `RESULTS-S4.md`) | restore the /home /project /scratch table in lean using-drac-clusters? stuck-rsync scenario (r8, r8n) x {lean, table, live} x 6, same day | lean 12/12, table 10/12, live 10/12: **table not the cause; S3's gap did not reproduce** (noise); not merged; S3 "Watch" line corrected in place |
| research skills (7) | T1 (`triggering/PROTOCOL-T1.md`, `RESULTS-T1.md`) | all seven installed together; 32 skill-blind prompts (2 direct + 2 indirect per skill, 4 controls) x 3, first Skill call within 4 turns | right skill 78/84, wrong 0, control false loads 0/12, direct 42/42; misses only on indirect prompts, none loaded by turn 4 (survey 9/12, explain 10/12): **no description under the 8/12 bar, no T2** |
| collaborating-on-research | S5 (`process-skills/PROTOCOL-S5.md`, `RESULTS-S5.md`) | session-record conventions chosen by the researcher (decisions also listed in STATUS; unchecked state as last observed + first check); b8 + r5 r6 b7 x 6, same day | guard 18/18 = 18/18; b8 6/6 vs 4/6, both conventions followed 6/6; a first launch with b8-specific examples aborted and fixed: **merged** |
| collaborating-on-research | S6 (`process-skills/PROTOCOL-S6.md`, `RESULTS-S6.md`) | 13 lessons from a five-month collaboration record, researcher's override of the stopping rule (interview 2026-12-07); c1-c3 (numbers in interview options, premise check, ruling scope) + r5 r6 b8 x 6, same day | guard 18/18 vs 17/18; target 14/18 = 14/18 (c1, c3 at ceiling; c2 rubric flaw, premise found 12/12 in both arms); "checked:" line written 0/6: **merged by rule, no measurable difference** |
| collaborating-on-research | S7 (`process-skills/PROTOCOL-S7.md`, amendment 1; `RESULTS-S7.md`) | researcher directives 2026-12-08: step-back at every stage boundary (fresh agent, strongest model), aim for work that matters, research taste, model-agnostic wording; t1 t3 target, t2/t2b over-rejection guard, r5 r6 b8 x 6 | **t3 step-back 6/6 vs 0/6**; t1 6/6 both (ceiling); strong result withheld 12/12 in both arms (t2 material flaw, t2b confounded): over-caution is base behaviour, not added; guards 18/18 vs 17/18: **merged** |
| explaining-derivations | X4 (`explaining-derivations/PROTOCOL-X4.md`, `RESULTS-X4.md`) | pipeline asked for vs hand-written, skill in both, X2's 8 cases x 2, same day; other-gaps judge given the whole paper | pipeline used 16/16; slip flagged 16/16 both; REAL gaps 2.81 vs 1.81, FALSE 0.38 vs 0.19 (margin 0.25); $2.93 vs $1.04: **keep** (rule: keep if not worse); *corrected 2026-11-29: the tool crashed in every run, so this compares a hand-run subagent + ledger workflow, not the tool (X5)* |
| explaining-derivations | X5 (`explaining-derivations/PROTOCOL-X5.md`, `RESULTS-X5.md`) | pipeline as default for numbered results, steered vs current, usual prompt, X2's 8 cases x 2 | criteria met on paper (gaps.json 15/16) but no subagent ran: **`run-explain.py` crashed in every X3-X5 run (scaffold lacked `_shared`)**; not merged; X3/X4 claims corrected in place |
| explaining-derivations | X6 (`explaining-derivations/PROTOCOL-X6.md`, `RESULTS-X6.md`) | X4 rerun with `_shared` installed (dev gate: tool runs end to end in the sandbox); pipeline asked for vs usual prompt, X2's 8 cases x 2 | tool assembled 16/16, 0 tracebacks; REAL 2.25 vs 1.62, FALSE 0.38 vs 0.56, slip 16/16 both, $2.40 vs $1.56: **keep**. With the tool working the usual prompt uses it 13/16 but never dispatches the subagent: the gain is the fresh-context expander |
| explaining-derivations | X7 (`explaining-derivations/PROTOCOL-X7.md`, `RESULTS-X7.md`) | SKILL.md line: hand each request to a subagent; usual prompt, X6's cases x 2, same day | dispatched 16/16 (current 0/16); FALSE 0.69 vs 0.31 (margin 0.25): **guard missed, not merged**; REAL 1.56 vs 1.44; **X6's subagent advantage did not replicate**; one case timed out in both arms (sensitivity: same verdict) |
| explaining-derivations | X8 (`explaining-derivations/PROTOCOL-X8.md` + amendments 1-2, `RESULTS-X8.md`) | X7 line rerun with power: X2's 8 cases x 4 per arm (64 runs), same `_shared` (wrong-proof fix + regex cache), limit 60 min with one retry; gain + guard rule (REAL +0.40, FALSE <= +0.25, slip >= -2/32) | **not merged**: REAL 1.69 vs 1.66 (gain missed), FALSE **1.19 vs 0.53** (guard missed), slip 32/32 both, dispatched 32/32 vs 2/32, $2.50 vs $1.56; **X7 replicated, X6's subagent gain was a one-day effect**; no hang (x2_d1_b fixed by the regex cache); 2 outage runs retried (amendment 2) |
| explaining-derivations | RD1 (`explaining-derivations/PROTOCOL-RD1.md`, `RESULTS-RD1.md`) | followability of existing documents: X8 `current` (32) vs X2 bare calibration (16), same 8 cases and prompt; Sonnet stand-in reader sees the document only, lists obstacles (jump, undefined, unstated, clash); rule: skill <= 0.75 x bare, lower in >= 5/8, misstatements guard | **no measurable readability gain**: 14.7 vs 13.9 obstacles per document (1.06x), lower in 3/8; misstatements 0 vs 0; fewer jumps, more undefined symbols with the skill; per 10k characters 5.4 vs 6.2 (not the criterion) |
| surveying-literature | A (`surveying-literature/PROTOCOL-A.md`) | 20 test drafts, 6 citations removed each | key non-memory Recall@30: bare 0.40, skill 0.38, self 0.41, script alone 0.05. No gain |
| surveying-literature | dev loop (`PLAN.md`, `dev_diag.py`) | 10 dev drafts | script variants (`--seedset`, `--rank coupling`, `--angles`) noise only; script-first workflow no gain; **search-method workflow +17 points** on non-memory refs |
| surveying-literature | B (`PROTOCOL-B.md`) | same 20 test drafts | search-method skill 0.52 vs bare 0.34: **+18.1 (criterion met, McNemar p=0.07)**; without any discard +11.7 (p=0.04, below the 15-point bar) |
| surveying-literature | B2 (`PROTOCOL-B2.md`) | 20 new test drafts, id-only contamination rule | skill 0.26 vs bare 0.20: **+6.0, criterion not met** (McNemar 3 vs 0, p=0.25); B+B2 pooled (secondary) 0.40 vs 0.31, +9.1, 11 vs 1, p=0.006. Skill kept; estimate +6 to +9 at 2.6x cost |
| surveying-literature | step 0 (`IMPROVEMENT-PLAN.md`) | 10 dev drafts, 1 run per arm | v3.1 (branch `surveying-v31`, b1594da): cost 0.64 of v2, non-memory 2/23 vs 4/23; **both thresholds missed**; measured anyway in B3 |
| surveying-literature | B3 (`PROTOCOL-B3.md`, frozen 7a99a33, amendment 1) | 35 new drafts (pool extended to reach 22 non-memory key refs), strict key rule | v3.1 0.205 vs bare 0.159: **+4.6, primary not met** (McNemar 5 vs 3, p=0.73); v3.1 - v2 = -2.2 (met); cost 0.75 of v2 (bar 0.70, not met); both skills lose memory-reachable recall (bare 0.92 vs 0.83) |
| surveying-literature | B4 (`PROTOCOL-B4.md`, `RESULTS-B4.md`) | B3's 35 drafts, v3.3 (lookup requires the memory list; branch `surveying-v33`) | key/memory@30 0.849 (bar 0.892; bare 0.922, v3.1 0.831): **criterion 1 missed**; key/non-memory 0.182, cost $1.31 (cheapest version): met. 23 of 25 misses never entered memory.txt (foundational works outside "closest prior work"). Not merged |
| surveying-literature | B5 (`PROTOCOL-B5.md`, amendment 1; `RESULTS-B5.md`) | foundations section the lookup requires (branch `surveying-foundations` 76e1a30, deleted 2026-11-21; frozen copy in `private/b3/run/b5/`) + same-day bare rerun; B3's 35 drafts x 2 per arm | key/memory@30 0.873 (bar 0.892; same-day bare 0.928, v3.3 0.849): **criterion 1 missed**; key/non-memory 0.159 (bar 0.175): **missed**; $1.34, met; never-listed misses 16 (v3.3 23); not merged. 19 drafts rerun after macOS purged their traces (guard: `_harness/persist_traces.py`); one timeout, verdict unchanged without it |

Spend: about $600 API-equivalent over 2026-10-08..10, about $134 more for B2 on 2026-10-11, about $290 for B3 on 2026-10-14..15, about $45 for protocol D on 2026-10-22..23 and $49 for D2-D4 on 2026-10-23, about $50 for E and about $100 for P1 (46 calibration and 16 test runs) on 2026-10-24. Runs repeatedly hit the account's session
limit; see the usage ceilings below.

## Open questions

1. surveying-literature: four measurements put the gain over the bare agent on hard references
   between +4.6 (B3) and +18 (B). v3.3 is live (B4): the lookup script requires the step-2 memory
   list, the cheapest version measured ($1.31 per run), key memory recall 0.849 against 0.831 for
   v3.1 but still below the bare agent's 0.922; 23 of 25 losses never entered the memory list. v3.4
   (asking for the foundations too, branch `surveying-v34` deleted at 347dab0) failed on dev:
   the foundations displaced close work in a single list. B5 (two sections, the lookup refusing
   without both) narrowed the loss to 0.873 vs the same-day bare 0.928, missed both recall bars,
   not merged: the foundations lists fill with generic ML staples, not the draft's own field. The
   lookup buffers its output, so a slow API loses the whole step (one B5 timeout).
2. verifying-bibliography: reduced to its script by protocols D-D4; protocol E on fresh
   bibliographies missed its recall criterion by one hit (0.83 vs 0.89 full, 0.86 bare). Kept.
   The given-name check at `MAJOR` (E2) gave 0.94 with 3 false-positive entries on the same
   bibliographies. On real errors the skill's measurable gain is cost (half the bare agent's).
3. verifying-proofs: no gain over the bare agent (P1); reduced without loss (P2). Lean 4 +
   Mathlib certification is the default for false-step and missing-assumption findings (L2-L4):
   a reliable certifier, not a discoverer. L5: 0 of 23 wrong findings certified; model-written
   plants never produced a wrong verdict, so the path "wrong verdict, then a certificate" is
   untested. 0801.4243's documented defect (U not a subspace) holds under flatness (`lean/L6/`)
   and is missed in 10 of 10 runs; a closure-check line was read and not applied (L7, branch
   `proofs-closure` deleted at 565e20c). L8 (two withdrawn papers): every flag real, no wrong
   verdict; on 1101.2597 the certificates were right but the locus wrong (adjoints certified
   inconsistent with a state system that is itself the documented defect). A structural check for
   related systems is set aside, like the closure check, unless the situation recurs.
4. Written instructions are not executed when they ask the agent to attend to something new
   (v3.2 memory list, optional Lean step, L7 closure check); structure the agent must answer
   (script output, a required input) is. Prefer structural fixes.
5. comparing-papers: told which paper to compare with, the bare agent catches misquoted
   numbers and misstated seed counts (C1); only budgets stated in other units survive. C1's skill
   gave +16.7 (p=0.375) without its extractor ever firing; C2's budget list the agent must answer
   gave +33.3 over bare (p=0.008 over runs; by case 4 of 8 favour, none against, sign test p = 0.06 one-sided; corrected 2026-12-06), merged. First structural change in the series that beats the
   bare agent on fresh material; the cost is narrower reviews.
6. reviewing-paper-sources (R1): the bare agent is at ceiling on internal inconsistencies
   planted in real drafts (~22/24 by content), and subtler plants cannot be built on them; the
   skill's gain is unmeasured. R2: no consistency gain in findings; the skill adds coverage. R3: a fixed form with a checker gives every review the same structure (18/18) and the highest coverage; merged. Not yet measured:
   explaining-derivations. proofreading-paper-writing (W1): gain only on vague intensifiers, no stability gain; reduced to a single-pass workflow without loss (W2). W3: a category form changes nothing, and on fresh unplanted drafts both skill arms cover about a third fewer judged-real defects than the bare agent (0.44 vs 0.68), from writing fewer rows; first form in the series that did not move coverage (it listed defect categories, not objects in the paper). W4: an open criterion recovers half the gap (merged). W5: a fresh-eyes second pass per section, enforced by a refusing merge script, passes the bare agent (0.64 vs 0.57) with fewer harmful edits, at 2.3x its cost (merged with a render guard). The prose version of the same pass was read and not executed. *Superseded 2026-12-07: the second pass was removed (no better than two bare runs at 2.3x; harm judge disputed, kappa -0.09 vs the researcher's labels); proofreading is single pass again (closing table).*

7. explaining-derivations (X3): in 32/32 runs the pipeline (plan, dispatch one subagent per claim,
   assemble with a gap ledger) was never used: agents ran `--plan-only` and wrote the companion by hand.
   *Corrected 2026-11-29 (X5): `run-explain.py` crashed with an ImportError in every X3-X5 run, because the scaffold
   never installed `_shared/latexmath`. The tool has never been measured; X4's "pipeline" was a hand-run workflow.* *X6 (2026-11-30, tool working): agents use the tool by default (13/16) but skip the subagent; dispatching it adds +0.6 real gaps, fewer false ones, 1.5x cost. Kept.* *X7 and X8 (2026-12-05, 32 runs per arm): a SKILL.md line insisting on the subagent is executed but adds no real gaps (1.69 vs 1.66) and doubles false ones (1.19 vs 0.53) at 1.6x cost; X6's subagent gain did not replicate. Subagent line closed, not merged.* *RD1 (2026-12-06): readability, the stated purpose, shows no gain over bare (14.7 vs 13.9 obstacles per document); the skill's difference is the gap ledger, not readability.*
   Everything X1-X3 measured is the SKILL.md text. Whether to drop the pipeline or make it the default for
   one-claim jobs is open (recorded on the researcher's decision, 2026-11-22). *Settled 2026-12-06 (closing table): thin template, pipeline optional.*

8. Process skills (S1): the bare agent already makes most of the right calls; the skills add lab-specific
   rules (24 h chunks) and would matter most where they fail to load (r5: collaborating-on-research never loaded
   on the sync-before-asking scenario, 6/6 fail). Triggering is the first problem; using-drac-clusters was
   barely exercised (1/15, generic cluster names). S2: descriptions that name the situations raise loading to
   34/48 and fix r5 (3/3); merged.

## Data

- Public in the repo: protocols, RESULTS, score summaries (`results/`), gold labels
  (`verifying-bibliography/gold.json`, `longtail/gold.json`, `surveying-literature/gold.json`),
  frozen self-written skills with sha256.
- Local only (gitignored `private/` folders): arXiv sources and disguised drafts with the build
  pipeline (`surveying-literature/private/make_drafts.sh`), memory probes, dev diagnoses, and
  every raw run with its full trace (`*/private/runs/*.jsonl.gz`). Re-score with `analyze.py` or
  `score.py` on those files.

## Running an evaluation (what actually works)

- `claude plugin eval <skill dir>` on a skill folder; cases as `case.yaml` with `execution.prompt`
  and `context.scaffold_script` (a file), run with `--scaffold --keep-temp`.
- The scaffold must copy inputs into the working directory, install a frozen `_shared` into
  `$HOME/.claude/skills/_shared`, and write the S2 key to `$HOME/.config/scholarly/s2_key`
  (secret-looking EVAL_ variables arrive empty).
- Bash has no network unless each host is granted:
  `--allow-tools "WebFetch(domain:api.crossref.org)" ...` (same grants for every arm).
- `EVAL_SCHOLARLY_DISABLE=openalex` in the parent environment passes through.
- Verify from the traces that the script ran; a passing run proves nothing.
- `_harness/extract.py` turns results into JSONL; `_harness/probe.py` runs no-tool memory probes;
  `_harness/run_until_clean.py` redoes cases lost to a usage limit; `_harness/usage_gate.py` gates
  batches on the account's utilisation; `_harness/gated_cases.example.sh` shows case-by-case gating.

## Usage ceilings

Evaluation must stay at or under 50% of the 5-hour window and 80% of the 7-day window. Read both
with `python3 _harness/usage_gate.py --read`; launch one case at a time behind
`usage_gate.py --five 0.40 --seven 0.75`; default to 2 runs per case, reuse baseline arms when the
setup is unchanged, use a cheaper model for development loops, and prefer overnight runs.
