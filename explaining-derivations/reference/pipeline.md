# The optional pipeline: run-explain.py

Moved word for word from SKILL.md on 2026-12-06, when the skill became a thin template (closing decision after the
step-back; `_evals/README.md`). The tool is optional. Its one measured gain (X6, a single 16-run day) did not
replicate: forcing its subagent dispatch added no real gaps and more false ones (X8: 1.69 vs 1.66 real, 1.19 vs 0.53
false, 1.6x cost). Use it for long proofs or many claims, where its notation-collision and hash guards matter most.

## Run it

```sh
python3 ~/.claude/skills/explaining-derivations/assets/run-explain.py main.tex \
    --out derivations/ --level grad-ml --plan-only
```

Run it by absolute path from the paper directory. Stdlib only; `latexmk` is used if
present, never installed (absent: the `.tex` is written and the run exits `2`).

- `--plan-only` **first, always**: it prints the plan and dispatches nothing.
- `--level undergrad | grad-ml | expert-shorthand` — see `reference/registers.md`
- `--verdicts review-assets/proofsteps.csv` — verdicts from `verifying-proofs`.
  Without them **every *Checked* cell reads *not run***, and the expander is
  forbidden to write one it did not receive
- `--claims thm:main` · `--only-flagged` · `--all-gaps` · `--no-pdf`

Outputs into `--out`: `<label>.tex`/`.pdf` per theorem, `index.md`, `gaps.json`,
`requests/*.json`, and `preamble.tex` (so the artifact builds without this skill).

## The workflow is three phases, not one command

**1. Plan.** `--plan-only` ranks claims by *load-bearingness* — a lemma the main
theorem leans on before an isolated corollary — and costs each in inference steps
rather than sentences. Choose what to expand.

**2. Dispatch one subagent per theorem.** The tool writes one
`explain-request/1` object per claim into `requests/`. Each carries the claim, the
proof's steps verbatim, the **frozen notation**, the definitions and results the
proof references, and any mechanical verdicts. The subagent returns one
`explain-fragment/1` object and **writes no files** — the dispatcher owns all I/O,
which is what makes assembly deterministic and notation collisions detectable.
See `reference/subagent-contract.md`.

**3. Assemble.** Rerun with `--fragments`. Fragments are validated, notation
collisions become gap rows, documents are built, and the gap ledger rolls up.

## Keeping independent fragments coherent

Four guards, because fragments are written by subagents that never see each
other's output:

1. **Frozen preamble**, computed before dispatch and passed read-only. A fragment
   containing `\usepackage`, `\newcommand` or `\documentclass` is refused — a
   fragment is a body, not a document. `macros_requested` is the sanctioned
   channel, and a granted macro is regenerated into *every* document.
2. **Symbol-collision detection** after all fragments return. Two expansions
   introducing the same symbol with different meanings produce a `NOTATIONAL` gap
   and a rename, never a silent overwrite.
3. **A controlled move vocabulary** — ~32 names, each with a canonical *Breaks
   if*. An off-vocabulary move is flagged, **not dropped**: losing the row would
   lose the explanation.
4. **Content-hash binding.** Every row carries the ledger step's hash, and a row
   whose hash no longer matches is refused rather than attached to a step that has
   since changed.

## Tool-specific limits

- **A proof written as running prose rather than `\begin{proof}` is invisible** to the tool,
  because the ledger cannot find it.
- **One PDF per theorem at `undergrad` register is a lot of paper.** `--only-flagged`
  narrows to steps a checker flagged or the author hedged; the gap ledger stays complete.
