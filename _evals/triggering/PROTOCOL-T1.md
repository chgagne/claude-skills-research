# Protocol T1: do the research skills load when a researcher asks in plain words?

Written 2026-11-28, before any prompt exists. Chosen by the researcher in an interview the same day (journal
`2026-11-28.md`, "Decision record: T1").

## Question

S2 showed that whether a skill loads decided more than what it says (rewritten descriptions: loading 22 → 34 of 48, and
the costliest miss fixed). The research skills' loading has been measured once, in passing (verifying-proofs 6/10
with a neutral prompt, L5). **When a researcher asks for one of these jobs in their own words, with all seven research
skills installed together, does the right skill load?**

## Skills and setup

reviewing-paper-sources, verifying-bibliography, verifying-proofs, comparing-papers, surveying-literature,
proofreading-paper-writing, explaining-derivations, installed together as one plugin (`private/run/bundle`, from main
at the commit in amendment 1). A smoke run confirmed the agent sees all seven next to the built-in skills.

## Prompts

28 prompts, 4 per skill, written by one subagent told not to read `~/.claude/skills/` or the memory. It gets
only a plain one-sentence purpose for each skill (written by Claude without the descriptions' trigger phrases) and
writes, per skill, 2 direct requests and 2 indirect ones (the need is clear, the task is not named: "my co-author sent
this, anything I should worry about before Friday?"). For each prompt it records the **intended** skill and any
**acceptable** alternatives (e.g. a request for a full review may also legitimately start with reviewing-paper-sources
calling another skill). It also writes 4 **control** prompts that need none of the seven (a plotting question, a LaTeX
compile error, a git question, an email draft). Each prompt names one of two working folders: an ML draft with figures,
tables and a bibliography (an R5 test paper), or a math draft with theorems and proofs (an X2 dev paper). The prompts
and their labels are committed (hashed) before any run.

## Runs and measure

3 runs per prompt (96 runs), claude-opus-5-5, tools Read, Glob, Grep, Skill, at most 4 turns (enough to decide which
skill to load; the task is not carried out). Per run, the **first** Skill call is classified: **right** (intended or
acceptable), **wrong** (another research skill), **none** (no research skill), or for controls **false load** (any
research skill). Classification is mechanical from the trace, with no judge.

Reported: right-load rate per skill, direct vs indirect, wrong-skill confusions (which skill loads instead), and the
false-load rate on controls.

**Decision rule, pre-registered:** a skill whose right-load rate is below 8/12 is a candidate for a rewritten
description, tested in T2 as in S2 (rewritten vs current, same prompts plus fresh ones). No bar for T1 itself: it is a
measurement.

## Cost

96 short runs (≤ 4 turns) at ~$0.05-0.15 ≈ $5-15; prompt-writing subagent ≈ $1.

## Amendment 1 (2026-11-28, prompts written, before any run)

- 32 prompts (`private/prompts.json`, sha256 **e9c389e0d19a**), by a skill-blind subagent: 2 direct + 2 indirect per skill, 4 controls;
  non-empty "acceptable" lists on review_d2, proofs_i1, proofs_i2, compare_i1, compare_i2, survey_i1, explain_i1.
- Bundle = the seven research skills from main (no research skill changed since X3's merge), frozen in `private/run/bundle`.
  Folders: ML = an R5 test paper with its figures and .bib; MATH = an X2 dev paper's tex (no plant file).
- Scorer `private/t1.py` (mechanical: the first Skill call per trace).
