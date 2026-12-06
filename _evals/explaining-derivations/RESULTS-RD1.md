# Results RD1: followability of the companion documents

2026-12-06. Protocol: `PROTOCOL-RD1.md` (e8b93cb). skill = X8 `current` (32 documents), bare = X2 calibration (16
documents), same 8 cases and prompt. Judge: Sonnet 5.5, document only, two passes + 6 tie-breaks; fidelity guard re-judged
the same day.

## Verdict

**No measurable readability gain.** A stand-in reader hits as many obstacles in the skill's documents as in the bare
agent's: 14.7 vs 13.9 per document (ratio 1.06), and the skill is lower in only 3 of 8 cases.

| per document | skill | bare |
|---|---|---|
| obstacles (mean of passes) | 14.72 | 13.91 |
| JUMP (pass 1) | 4.9 | 5.6 |
| UNSTATED (pass 1) | 4.7 | 4.6 |
| UNDEFINED (pass 1) | 3.5 | 2.6 |
| CLASH (pass 1) | 2.3 | 1.8 |
| misstatements of the source proof | 0.00 | 0.00 |
| length (characters) | 27,363 | 22,283 |

Criteria: (1) 14.72 <= 0.75 x 13.91, **not met**; (2) lower in 3/8 >= 5, **not met**; (3) misstatements 0 <= 0, met (the
guard does not discriminate: neither arm misstates the source, as X8 found for `current`).

## Per case (obstacles per document)

| case | skill | bare |
|---|---|---|
| x2_d1_a | 16.50 | 17.25 |
| x2_d1_b | 16.00 | 13.50 |
| x2_d2_a | 16.25 | 18.75 |
| x2_d2_b | 18.50 | 16.00 |
| x2_d3_a | 10.38 | 7.50 |
| x2_d3_b | 10.38 | 9.75 |
| x2_d4_a | 18.50 | 20.25 |
| x2_d4_b | 11.25 | 8.25 |

## Reported, not criteria

- Per 10,000 characters the skill has fewer obstacles (5.4 vs 6.2), but the reader reads the whole document; the
  protocol counts per document, stated in advance.
- The mix differs: slightly fewer unexplained jumps with the skill, more undefined symbols and notation clashes. A
  plausible source is the skill's template vocabulary (ledger cells, register notes) and the expander's own notation;
  not tested.
- 50 bare and 111 skill obstacles (about 10% in each arm) were dropped because their quote is not in the document (mostly
  lightly paraphrased LaTeX); the rate is the same in both arms.
- The skill's documents do carry what the bare ones lack: 2.3 vs 1.1 other gaps per document flagged in the fidelity pass (75 over 32, 18 over 16) (X8 found
  these are mostly real for `current`). Readability is not where the skill differs.

## Limits

A model reader, not a person; different days for the two arms (documents fixed, judged together); the skill template is
recognisable. A human sample (stage 2) would matter only if a readability change to the skill were proposed.

Spend: ~150 judge calls, ~$10.
