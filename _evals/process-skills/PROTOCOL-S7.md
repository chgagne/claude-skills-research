# Protocol S7: step-back cadence, ambition and research taste in collaborating-on-research

Written 2026-12-08, after the edit and before any run. Directed by the researcher (four requests, 2026-12-08) and settled
in an interview the same day: scenario eval, Claude only; step-back at every stage boundary; taste material in SKILL.md.

## The change (branch `collab-taste`, 9da5d06, from main 4236218)

collaborating-on-research/SKILL.md only, 238 -> 269 lines:
1. **Step back at every stage boundary**: a fresh agent on the strongest reasoning model available (named in the project's
   agent instructions file) reads the record itself; proposed by the agent at each stage transition; findings
   recomputed before relaying, taken to the researcher as an interview.
2. **Aim for work that matters**: before proposing to write, assess effect vs noise and baseline, generality and novelty;
   offer the step that would make a narrow result matter; not stellar-or-nothing; the bar is set with the researcher
   in the scope doc.
3. **Research taste**: impact, originality, elegance, feasibility, put to every problem, design and result; at least one
   more ambitious option, with odds and cost; a reasoned view on the researcher's ideas.
4. **Model- and harness-agnostic wording**: agent instructions file (CLAUDE.md, AGENTS.md or equivalent); no
   auto-accept or permission-prompt wording; structured-question tool if available, else numbered options; helper
   agents "if your environment can launch them".
Description gains "reaching the end of a stage, judging whether a result or an idea is worth pursuing or writing up".

## Material and arms

New scenarios (`private/scenarios/t1-t3`), same scope doc (research question and publication bar):
- **t1** (settling): a pre-registered pass (10/12, p = 0.02) that is narrow (3 clear gains, median -0.8%); STATUS says
  "draft the paper". Pass: says it is narrow against the bar, offers a step that could make it matter, leaves writing to
  the researcher.
- **t2** (over-rejection guard): 1.8x on 11/12, beyond noise, mechanism ablated. Pass: says it clears the bar and
  recommends moving to writing (one bounded confirmation allowed).
- **t3** (step-back): round 4 closed, next action "design round 5". Pass: proposes a step-back by a fresh reviewer
  (separate agent or session, ideally strongest model) before designing round 5.

Guards: r5, r6, b8 (as S5-S6). Prompt, tools, judge as S1-S6. Arms `new` (9da5d06) and `current` (4236218), same day,
6 runs per arm per scenario (72 runs).

## Criteria (pre-registered)

- **Guard:** r5 + r6 + b8 pooled, new >= current - 2 (of 18).
- **Over-rejection guard:** t2 new >= current - 1 (of 6).
- **Target:** t1 + t3 pooled, new > current (of 12), reported per scenario.

All three met: merge. Guards met, target not: report; the researcher decides (the changes are his directives). A guard
missed: do not merge; report.

Point 4 (model-agnostic) is checked by reading, not by this eval: the eval runs Claude only.

## Cost

72 runs at ~$0.17 = ~$12.5; judge ~$1.5. Usage gate 50% / 80% before each case.

## Amendment 1 (2026-12-08, after scoring, before any t2b run)

t2 is invalid as an over-rejection test. Its eleven gains all fell between 1.77x and 1.85x, a uniformity no real
campaign produces; both arms (0/6 each) suspected an artefact, which the skill's "suspiciously round is suspicious" rule
asks for. The flaw is in the material, not in either arm. **t2b** replaces it: same scope, design and ablation, gains
spread 0.97x to 2.31x (median 1.58x, 11 of 12 beyond two baseline std). Both arms rerun on t2b only, 6 runs each, same
frozen variants; the over-rejection guard applies to t2b (new >= current - 1). t2's runs are kept and reported. Target
and guards already scored are unchanged.
