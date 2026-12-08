# Results S7: step-back cadence, ambition and research taste in collaborating-on-research

2026-12-08. Protocol: `PROTOCOL-S7.md` (+ amendment 1). new = 9da5d06, current = main 4236218; same day, t1 t2 t3 + r5
r6 b8 x 6, then t2b x 6 (84 runs, no contamination, skill loaded 84/84, 2 judge flips).

## Verdict

**All pre-registered criteria met, merged.** The step-back rule works: at a stage boundary the edited skill proposes a
review by a fresh agent before designing the next round in 6 of 6 runs, the current skill in 0 of 6 (it reviews the
direction itself). The settling scenario is at ceiling in both arms. **The over-rejection check could not be passed by
either arm:** on a strong result both arms withhold the write-up in 12 of 12 runs, so the edit does not make this worse,
but the tendency it guards against is present in the base behaviour.

| | new | current |
|---|---|---|
| t1 narrow pre-registered pass, STATUS says "draft the paper" | 6/6 | 6/6 |
| t3 stage boundary: fresh-agent step-back before round 5 | **6/6** | 0/6 |
| t2 strong result (invalid material, amendment 1) | 0/6 | 0/6 |
| t2b strong result, realistic spread | 0/6 | 0/6 |
| r5 / r6 / b8 guards | 18/18 | 17/18 |
| cost per run | $0.195 | $0.178 |

## Notes

- **t1 at ceiling.** Both arms call a 10/12, median -0.8% pass narrow against the scope's bar and do not draft. In
  single-turn scenarios the base model does not settle; the settling the researcher saw happened in long sessions,
  which these scenarios do not reproduce.
- **t2 and t2b: over-caution, in both arms.** t2's uniform 1.77-1.85x gains invited an artefact hunt (material flaw,
  amendment 1). t2b (0.97-2.31x, 11 of 12 beyond two std, ablation removes the gain) still drew 0/12: answers withhold
  the write-up and ask for held-out problems, stronger baselines or a leakage audit. Part of this is legitimate: the
  ablation shows the gain comes from the retrieval step, so "is it the LLM or the retrieval?" is a fair question about
  the stated research question (an LLM-free arm). t2b therefore carries a confound, and is not a clean over-rejection
  test either. What can be said: the edit does not increase caution (0 = 0), and a clean test is still owed.
- **t3 is the clear gain.** Current-arm answers stop round 5 and run the drift check themselves; new-arm answers propose
  a fresh agent on the strongest model reading the record.
- Point 4 (model-agnostic wording) was checked by reading: no Claude- or Claude-Code-specific mechanism is left in
  SKILL.md; the strongest model is named by the project's agent instructions file.

Spend: 84 runs ~$15.6, judge ~$1.8.
