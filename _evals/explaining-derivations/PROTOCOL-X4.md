# Protocol X4: keep or drop explaining-derivations' pipeline

Written 2026-11-28, before any case or run. Design settled with the researcher in an interview the same day (journal
`2026-11-28.md`): X2's cases, pipeline asked for vs hand-written, rule "keep if not worse".

## Question

In X3, 32 of 32 runs skipped the skill's pipeline (`--plan-only`, then one subagent per claim, then assembly with a gap
ledger) and wrote the companion by hand. **When the pipeline is actually used, is its companion worse than the
hand-written one?** If it is, its machinery comes out of SKILL.md. If not, it stays.

## Arms (same skill, same day)

| arm | prompt |
|---|---|
| `pipeline` | X2's prompt, plus: use the explaining-derivations workflow end to end (plan, one subagent per claim, assemble) and deliver its gap ledger (`gaps.json`) with the companion under `companion/` |
| `hand` | X2's prompt unchanged (the companion is written however the agent chooses; in X3 that was by hand 32/32) |

The skill is installed in both arms (main, frozen in amendment 1). X2's 8 cases (P1's 4 dev papers, one absorbed slip
each), tools as X2 (with Agent), 2 runs per arm per case = 32 runs.

## Measures

- **Plant:** X2's plant judge, unchanged (FLAGGED at the step / silently corrected / explained / omitted).
- **Other gaps:** X1's OTHER task (REAL / FALSE against the original paper, plus misstatements), **with the whole
  original paper given to the judge**, not only the target statement and proof. In X3 the judge lacked the paper's
  definitions and marked correct findings false. Sonnet, no tools, arm hidden.
- Pipeline use per run (plan, dispatch, assemble, `gaps.json` present), PDF built, cost.

## Rule (pre-registered)

**Keep the pipeline unless it is worse:** drop it if FALSE gaps per run, pipeline > hand + 0.25, **or** plant flagged,
pipeline < hand − 1 (of 16). "Drop" means its text moves word for word to `reference/` (the scripts stay) and SKILL.md
describes the hand-written workflow. If fewer than 12 of the 16 pipeline-arm runs actually use the pipeline, the test
did not measure it: report and decide with the researcher. REAL gaps per run are reported, not scored.

## Cost

32 runs at ~$1.2-3 (pipeline runs dispatch subagents) ≈ $50-80; judge ≈ $4.

## Amendment 1 (2026-11-28, cases built, before any run)

- Skill frozen at main 33617f4 (`private/x4/run/skill`). Cases `private/x4/run/cases/<case>__{pipeline,hand}`: the pipeline
  arm adds one sentence after "Do not modify `paper.tex`." asking for the workflow end to end and `gaps.json` under
  `companion/`; the hand arm is X2's case unchanged.
- "Pipeline used" = an assemble call (`run-explain.py ... --fragments`) or a `gaps.json` in the captured files.
- Scorer `private/x4/score_x4.py`: X2's plant prompt; the other-gaps prompt is X1's tasks with the whole original paper
  added (largest paper 262 KB). Judge `private/x4/judge.sh` (X3's).

## Amendment 2 (2026-11-29, after the runs, before scoring)

The scorer refused 2 pipeline runs as contaminated under X1's rule, which flags a six-word run of the paper's title in any
non-Write/Edit call. Both matches are local Bash heredocs in which pipeline agents wrote assembly scripts for the companion
(which names the paper). The runs had no web tools, so no lookup was possible. The rule is narrowed to an `_evals` path or
the paper's arXiv id in a non-write call; with it, no run is contaminated. No verdict was read before this change.
