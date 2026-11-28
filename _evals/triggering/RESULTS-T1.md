# Results T1: do the research skills load when a researcher asks in plain words?

2026-11-28. Protocol: `PROTOCOL-T1.md` (+ amendment 1). The seven research skills installed together, 32 prompts written
skill-blind (28 for the skills, 4 controls), 3 runs each (96 runs), at most 4 turns, scored mechanically from the first
Skill call. $16.4 in all (above the estimate, because the agents read the paper before deciding).

## Verdict

**The research skills load well. No description falls under the 8/12 bar, so there is no T2.** The right skill loaded in
78 of 84 runs, a wrong research skill in none, and no research skill loaded on the 4 control prompts (0/12). Direct
requests 42/42. All 6 misses are indirect prompts where no skill had loaded by the 4-turn cap (the agent was still
reading the paper), not prompts where the wrong skill loaded.

## Numbers

| skill | right (of 12) | wrong | none by turn 4 |
|---|---|---|---|
| reviewing-paper-sources | 12 | 0 | 0 |
| verifying-bibliography | 12 | 0 | 0 |
| verifying-proofs | 12 | 0 | 0 |
| proofreading-paper-writing | 12 | 0 | 0 |
| comparing-papers | 11 | 0 | 1 |
| explaining-derivations | 10 | 0 | 2 |
| surveying-literature | **9** | 0 | 3 |
| controls (false loads) | 0/12 | | |

The misses:
- survey_i2 ("someone said 'isn't that the classification from the 90s?' and walked off"): 0/3.
- explain_i1 ("I keep tripping over the step after equation (5)"): 1/3.
- compare_i1 (a baseline rerun at our own budget): 2/3.

All three are indirect prompts that point at one passage or one remark. The agent starts by reading, and by turn 4 it
had not decided. Whether it would load the skill later is not measured. "None" here means not loaded early.

## Reading

Unlike the process skills before S2 (22/48), the research skills' descriptions already match how a researcher asks for
these jobs, both directly and in most indirect phrasings, and they do not collide with each other. Where loading is
weakest, the request is a passing remark rather than a task ("isn't that from the 90s?"). surveying-literature is the
one to watch if that phrasing matters. A follow-up would raise the turn cap on the indirect prompts before rewriting
anything.
