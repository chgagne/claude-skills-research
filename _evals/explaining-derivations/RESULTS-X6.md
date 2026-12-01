# Results X6: the pipeline with the tool actually running

2026-11-30. Protocol: `PROTOCOL-X6.md` (+ amendment 1). X4's design rerun with `_shared` installed by the scaffold. Skill
main 4ad19f4 in both arms; X2's 8 cases × 2 runs × {pipeline asked for, usual prompt}, same day (32 runs, no
contamination). Dev gate passed (the tool planned, dispatched, and assembled in the sandbox). Judges as X4 (whole-paper
other-gaps judge; 0 plant flips).

## Verdict

**Keep the pipeline. Measured for real this time, it finds more real gaps and fewer false ones.** The tool assembled
cleanly in 16/16 pipeline-arm runs, with 0 tracebacks in any run. Against the usual prompt: REAL other gaps 2.25 vs 1.62
per run, FALSE 0.38 vs 0.56, slip flagged 16/16 both, at $2.40 vs $1.56 per run (1.5x).

| per run | pipeline asked for | usual prompt |
|---|---|---|
| slip flagged at the step | 16/16 | 16/16 |
| other gaps judged REAL | **2.25** | 1.62 |
| other gaps judged FALSE | **0.38** | 0.56 |
| tool plan / assemble / gaps.json | 16 / 16 / 16 | 16 / 13 / 13 |
| subagent dispatched | **16/16** | 0/16 |
| cost | $2.40 | $1.56 |

Rule (X4's): drop if FALSE(pipeline) > FALSE(usual) + 0.25 (0.38 vs 0.56: no) or flagged(pipeline) < flagged(usual) − 1
(16 vs 16: no). **Keep.** Validity: tool assembled cleanly in 16/16 (bar 12).

## What actually differs between the arms

With the tool working, **the agent uses the pipeline by default**. With the usual prompt, 13 of 16 runs planned, assembled
through the tool and produced its ledger. What they skip is the **subagent**: they write the expansion themselves, in the
main context. Asked for the full pipeline, every run dispatches a fresh subagent from the frozen request. So the +0.6
real gaps and the lower false-gap rate belong to the fresh-context expander, which is the design the skill describes
(the expander sees only the request: the claim, the steps verbatim, the frozen notation, the referenced results).

This withdraws the premise of X5. "Agents skip the pipeline by default" was an artifact of the crashing script. The open
question is now narrower: should SKILL.md insist on dispatching the subagent, which is the part the agent leaves out,
at about 1.5x the cost?

## Tool limitation seen in the dev gate

In the gate run (X1's d2_algebra), the tool attached the lemma to the wrong proof, and the agent assembled from a trimmed
local copy of the paper. Not seen in the 32 test runs' outcomes (all assembled cleanly), but worth a ticket.

Spend: 32 runs ~$63, dev gate ~$5, judge ~$5.

> **Note (2026-11-30, after the wrong-proof fix).** In one of the 8 cases, x2_d2_a, the tool attached no proof to the target
> claim (`thm: M estimation`): its appendix proof, introduced by a `\subsection*{Proof of Theorem \ref{...}}` heading,
> had been bound to another lemma. On that case the pipeline path could not plan the target, and agents had to work
> around it. The other 7 cases bind identically before and after the fix (checked). The verdict is unchanged in
> direction; that case's pipeline-arm runs measured a workaround, not the tool.
