# Protocol RD1: are the companion documents more followable with the skill?

2026-12-06. Committed before any judge call. Design chosen by the researcher (interview 2026-12-05/06, journal).

## Question

SKILL.md promises a document "readable by an undergraduate engineer or an ML graduate student without formal maths
training". X1-X8 measured gaps, slips and fidelity, never readability. RD1 asks: does a reader of that kind hit fewer
obstacles in the skill's document than in the bare agent's?

## Material (existing documents, no new runs)

- **skill**: the 32 documents of X8's `current` arm (main eb7964c), X2's 8 cases x 4 runs, 2026-12-05 (x2_d2_a runs 0-1
  are the amendment-2 retries).
- **bare**: the 16 documents of X2's calibration (bare agent, no skill), same 8 cases x 2 runs.
- Same prompt word for word (it names the reader: "an ML graduate student without formal mathematical training"); only
  the timeout differs (2400 vs 3600 s; no bare run timed out). Different days and model sessions: noted, not controlled.
- Every document is judged for the reader the prompt names (= the default `grad-ml` register; some skill runs also
  called `--level undergrad`, which targets an easier reading; they are judged for the same reader).
- Documents: every `.tex` under `companion/`, concatenated (as in X1-X8), mean length bare ~22k, skill ~27k characters.

## Judge

- **Followability** (primary): Sonnet 5.5, no tools, sees the document only (the reader has nothing else). It lists every
  obstacle the reader would hit, each with a verbatim quote and a type: JUMP, UNDEFINED, UNSTATED, CLASH. Correctness,
  length and style are excluded by the prompt. Two independent passes; a third when the two counts disagree by more than
  max(2, half the larger). Per document: mean of the two passes, or median of three.
- An obstacle counts only if its quote is found in the document (whitespace-normalised, first 120 characters); dropped
  ones are reported.
- **Fidelity guard**: X8's prompt (whole original paper + document; misstatements of the source proof), re-run the same
  day on all 48 documents, because the judge drifts between days and X2 never judged the bare documents for it.
- Arms hidden behind hashed names, prompts in seeded random order. The skill's document template is recognisable;
  blinding is to names only.

## Pre-registered decision (code: `private/rd1/score_rd1.py`, `decide`, tested in `test_rd1.py`)

1. obstacles per document, skill <= 0.75 x bare;
2. skill lower than bare in at least 5 of 8 cases (per-case means; ties are not wins);
3. guard: misstatements per document, skill <= bare.

All three: "SKILL MORE FOLLOWABLE". Otherwise: "NO MEASURABLE READABILITY GAIN". The verdict string carries the
magnitudes. The scorer refuses unless every document has both passes, any needed tie-break, and the fidelity judgment.

Reported, not criteria: per-case table, obstacle types per arm, dropped quotes, document lengths.

## Limits stated in advance

- A model standing in for a reader is not a reader. A null or a win here is the judge's view; a human sample would be
  stage 2 if the result is used to change the skill.
- Longer documents give more places to stumble and more places to explain; obstacles are counted per document, not per
  character, because the reader reads the whole document.

## Cost

96 followability calls (~25k characters each) + ~10 tie-breaks + 48 fidelity calls (whole paper) ≈ $8-12. Behind
`usage_gate.py --five 0.50 --seven 0.80`.
