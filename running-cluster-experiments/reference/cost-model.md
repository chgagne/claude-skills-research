# Cost model: measurements and incidents

Moved verbatim from SKILL.md. The rules themselves stay in SKILL.md.

## Interactive allocations: measured queue times

Short interactive requests usually start in seconds — a measured example: a
1-hour CPU job and a 30-minute GPU job on a busy cluster both began within ~2
minutes, while an 8-hour job on the same cluster waited 13 hours. **Asking for
less gets you compute faster than not asking at all.**

## Three ways budgets die

Budgets die three ways. Each later one survives a calibration careful enough to
defeat the earlier ones.

**1. Extrapolating across scale.** A `--time` budget carried a comment grounded
in a careful 7B-model calibration; the same code at 32B cost **~170 s/generation
instead of ~37 s** — the job needed 9 h and asked for 8. The calibration was
honest and the arithmetic was right. The model changed underneath it.

**2. Extrapolating across units — measuring *a* unit instead of the *worst*
one.** A campaign of 12 cells over 4 datasets was calibrated on one cell: 136
s/generation, corrected for trend, projected 4.6 h, walltime set to 8 h. That
projection was *correct* for its dataset — the three cells of it finished in
4:18, 4:38 and 4:55. A different dataset in the same campaign ran at **385
s/generation and was killed at generation 74 of 100**, needing ~11 h. It wrote
nothing and cost 16 GPU-hours. Within that slow dataset, one seed finished in
7:01 while another projected 10.7 h — **so even the dataset was not the right
unit of cost.**

**3. Extrapolating across machines — and agreement between two of them proves
nothing about a third.** A single-threaded CPU workload was measured at **179
ms/unit on a laptop** and, independently, at **179 ms/unit on cluster A**. Two
machines, two separate measurements, exact agreement. On cluster B the same code
ran at **459 ms/unit — 2.6x** both anchors. Nothing was wrong with either
measurement; per-core performance simply differs between clusters, and CPU-only
work has no GPU to hide behind. The agreement felt like corroboration and was
only a coincidence of two similar machines.

## Margin against an untrusted anchor

- **Margin computed against an untrusted anchor is not margin.** In that same
  campaign the walltime was set to what looked like ~10x the projection. Measured
  against what the tasks actually did, the real headroom was **1.5x** — the
  slowest task used 68% of its budget. The request survived because it was sized
  generously on principle, not because the projection was good.

## Trend and extrapolation distance

- **Watch the trend, not the mean.** Per-generation cost rose 140 s → 204 s as
  one run progressed; measured over 7 generations vs 100, the early mean
  underestimated by a factor of 1.20. Correct for it explicitly.
- **The underestimate grows with the extrapolation distance.** Same code, same
  cell, same machine, cost per unit at three run lengths: **459 ms at 100 units,
  564 ms at 1,000, 678 ms at 10,000.** Budgeting the longest run from the
  shortest run's rate underestimates by **1.48x**; from the middle run's rate, by
  1.20x. When a workload's cost is a function of its own accumulated state, a
  short calibration is not a cheap approximation of a long one — it is a biased
  one, and the bias scales with how far you extrapolate.

## Passages shortened in SKILL.md, kept verbatim

### Never compute on a login node

Login nodes are shared by hundreds of people and staff kill offenders. `squeue`,
`ls`, `sacct`, `diskusage_report`, editing, `sbatch`, file transfer: fine.
**Anything that loops over data, parses a large file, trains, plots, or runs for
more than a few seconds: not fine** — including "just this once to check
something", and including work you started before realising how big it was.

There is always an alternative, so there is never an excuse. **Interactive
compute is a normal allocation, not a special favour:**

If interactive scheduling is genuinely slow, the answer is `sbatch`, not the
login node.

### Build a cost model before you choose a walltime

**Measure per-unit cost at the real configuration, on the machine that will run
it, then multiply.** Not at a smaller model, not at a shorter run, not on a
different cluster, not from last quarter's estimate.

Budgets die three ways. Each later one survives a calibration careful enough to
defeat the earlier ones.

- **Measure on the cluster you will submit to.** A rate carried over from another
  cluster is an estimate, not a calibration, however carefully it was taken.
- **Two agreeing anchors are not a trend line.** Independent measurements
  agreeing raises your confidence in *those* machines and tells you nothing about
  a third. Treat cross-machine transfer as unmeasured until measured.
- This applies hardest to **CPU-bound** work, where the node's cores are the
  whole story. GPU work is often dominated by an identical accelerator and
  transfers better — but the CPU-side client, data loading and startup do not.
- **Margin computed against an untrusted anchor is not margin.** In that same
  campaign the walltime was set to what looked like ~10x the projection. Measured
  against what the tasks actually did, the real headroom was **1.5x** — the
  slowest task used 68% of its budget. The request survived because it was sized
  generously on principle, not because the projection was good.

- **Time the MOST EXPENSIVE unit, not a convenient one.** If you cannot tell
  which that is in advance, time one per stratum (per dataset, per model, per
  problem size) — the strata are exactly the axes you expect cost to vary along,
  which is usually the axes your experiment varies.
- **Then add margin for variance *within* a stratum**, which is separate from
  and can rival the variance between strata.
- **Watch the trend, not the mean.** Per-generation cost rose 140 s → 204 s as
  one run progressed; measured over 7 generations vs 100, the early mean
  underestimated by a factor of 1.20. Correct for it explicitly.
- **The underestimate grows with the extrapolation distance.** Same code, same
  cell, same machine, cost per unit at three run lengths: **459 ms at 100 units,
  564 ms at 1,000, 678 ms at 10,000.** Budgeting the longest run from the
  shortest run's rate underestimates by **1.48x**; from the middle run's rate, by
  1.20x. When a workload's cost is a function of its own accumulated state, a
  short calibration is not a cheap approximation of a long one — it is a biased
  one, and the bias scales with how far you extrapolate.
- **Set the walltime per stratum, not globally.** When one stratum needs 2x the
  others, give the longer walltime *only to that stratum*. Raising it for
  everything makes every task queue worse to protect a minority — and on a
  bucketed scheduler it can push the whole campaign into a scarcer partition.
  **An array shares one `--time` across all its tasks, so this means one array
  submission per stratum**, not one array over the whole grid. Sizing every cell
  to the worst stratum is the convenient choice and the wrong one.
- **Record the measured rate next to the `--time` line**, with the configuration
  AND the unit it was measured on. "4.6 h/cell" is a trap; "4.6 h/cell on
  dataset X, 11 h on dataset Y" is a budget.
- Round `--time` *down* into a partition bucket (see `using-drac-clusters`), but
  never below the measured cost.

### Fixing a walltime after submission

`scontrol update JobId=<id> TimeLimit=<new>` on a PENDING job **is accepted but
does not re-route its partition.** Raise the limit past the current partition's
cap and you get a job that is legal, eligible, and unschedulable in the queue it
is sitting in — visible only as an ordinary `(Priority)` wait. Cancel and
resubmit instead, so the normal time-based routing runs again. Check the caps
first:

