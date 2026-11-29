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
