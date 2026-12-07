---
name: explaining-derivations
description: Use when a proof or derivation needs to be made explicit step by step — expanding a paper's algebra for a reader without formal mathematical training, producing a worked companion document, or establishing whether a derivation can be justified at all. Triggers on "explain this derivation", "walk me through this proof", "expand the algebra", "I can't follow this step", "make this readable for a non-mathematician", or a referee needing to show why a step does not follow.
---

# Explaining Derivations

## Overview

**An expansion that cannot be completed is evidence against the derivation.**

That is what separates this skill from pedagogy: a step that resists being made explicit
tells you about the proof, not the reader. It leaves as a gap-ledger row with a severity,
and the ledger feeds back into the review as findings.

So the deliverable is two things at once: a standalone LaTeX document per theorem,
readable by an undergraduate engineer or an ML graduate student without formal
maths training, **and** a ledger of every step that could not be written down.

**Core principle: never manufacture a justification.** The most readable register invites a
plausible reason for a step nobody checked; every rule below exists for that.

## Write the document yourself

Read the proof and everything it references (definitions, standing assumptions, earlier
results), then write one standalone `.tex` per theorem under `derivations/` (or the folder
the user names), build it with `latexmk` if present, and look at the pages. Pick the
register from `reference/registers.md` (`grad-ml` unless the user says otherwise). Never
modify the paper; the document is a companion.

For long proofs or many claims, an optional tool plans, dispatches one subagent per
theorem and assembles with notation-collision checks: `reference/pipeline.md`. It is not
the default: its measured gain did not replicate (see below).

## The step block

Each step renders as two bands: the mathematics on top with the move as a tag,
the small print below.

```
Step 4                                    apply-named-inequality:jensen
  FROM   E[ sum_i f(x_i) ]
  TO     sum_i E[ f(x_i) ]
  ----------------------------------------------------------------
  Licensed by  Jensen's inequality
  Breaks if    the sum is infinite -> needs dominated convergence
  Checked      MAJOR by sideconds (checks/proof-thm-elbo-s04.py)
  In words     averaging a total is the same as totalling the
               averages, as long as there are finitely many terms
```

Moves come from `reference/move-vocabulary.md` when one fits; an off-vocabulary move is
named plainly, not dropped. **Render the pages and look at them**: wide content is
clipped silently and still produces a PDF.

## `Licensed by` is a closed set of five

| Kind | Meaning |
|---|---|
| `equation` | a labelled equation in this paper |
| `citation` | a cited result, with its bib key |
| `named-result` | an entry from the move vocabulary |
| `local-result` | another theorem of this paper, by its `\ref` label |
| `not-established` | **nothing in the paper licenses this move** |

No free-text licence. **If one rule in this skill survives, it should be this one:** a
fabricated justification is worse than an admitted gap, and `not-established` is a
first-class answer, not a failure. The `Checked` cell reads *not run* unless a verdict
from `verifying-proofs` was supplied; never write one you did not receive.

## The gap ledger

| Severity | Meaning |
|---|---|
| `BLOCKING` | The step could not be justified at all. The derivation has a hole here until someone supplies what would close it. |
| `SUBSTANTIVE` | Justifiable only under an assumption the paper never states. |
| `NOTATIONAL` | A symbol collision, an undefined symbol, notation that shifts meaning mid-proof. |
| `COSMETIC` | An index slip that does not threaten the argument. |

The ledger closes each document, one row per gap: step, severity, what is missing, what
would close it. A `BLOCKING` gap is rendered **inline, where the step would have been**,
as well as in the ledger: a gap relegated to an appendix reads as an afterthought.

**"No gaps" is stated explicitly, never implied by an empty section**, and it says
what it means: the expansion was completed, not that the theorem is true.

## Failure is a result

If a derivation cannot be finished, the document gets a section titled *"This derivation
could not be expanded"* carrying the partial ledger. That is the thesis in operation,
not an error path, and it is why the skill never silently produces a shorter document.

When `latexmk` is absent: a question for the user, never an install. Write the `.tex`
and say it was not built.

## Limits

- **It explains; it does not verify.** A step rendered with a licence is a step
  someone could justify, not a step proved correct.
- **Two expanders will not agree on a gap's label.** Read the gap, not its label.
- **A derivation with no gaps has been made explicit, nothing more.** It is not a
  proof that the theorem holds.
- **It never rewrites the paper's proof.** The document is a companion (Mode B rule).

## Measured results (`_evals/explaining-derivations/`)

- **Slips:** asked only to explain a proof, the bare agent flags a planted false step or absorbed
  slip in 38 of 40 runs (X1, X2); the skill also flags it (32/32, X8), so it adds nothing there.
- **Readability:** a model reader hits as many obstacles in the skill's documents as in the bare
  agent's, 14.7 vs 13.9 per document (RD1). The skill does not make documents easier to follow.
- **What it adds:** the gap ledger. With it, documents flag about twice as many other gaps as the
  bare agent's (2.3 vs 1.1 per document, RD1), mostly real (X8: 1.66 real, 0.53 false per run), and state "no gaps" explicitly.
- **The pipeline:** one day showed a gain from its subagent dispatch (X6); forcing the dispatch
  added no real gaps and more false ones on two later days (X7, X8: 1.69 vs 1.66 real, 1.19 vs
  0.53 false, 1.6x cost). Hence optional (closing decision, 2026-12-06).
- **On a real draft**, one 22-step claim gave 6 gaps (2 `BLOCKING`) at steps no mechanical checker
  reached. History of the dispatch runs: `reference/development-history.md`.

## See also

- `reference/pipeline.md` — the optional run-explain.py tool: plan, dispatch, assemble, coherence guards
- `reference/registers.md` — what each of the three registers says and omits
- `reference/move-vocabulary.md` — the controlled move list and its canonical *Breaks if* clauses
- `reference/gap-ledger.md` — severities, and why an uncompletable expansion is evidence
- `reference/subagent-contract.md` — the tool's request and response, versioned
- `verifying-proofs` — produces the verdicts this skill renders
- `reviewing-paper-sources` — phase 0 offers this skill; phase 4b invokes it
