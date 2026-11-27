# Incidents behind the rules

Moved verbatim from SKILL.md. The rules themselves stay in SKILL.md.

## One resource class per job: a CPU arm holding two H100s

A concrete failure: three experimental arms ran in one GPU job. The `classic`
arm needed no GPU at all — 0.18 s/generation of pure CPU arithmetic — and held
two H100s while it ran. The two LLM arms needed ~4.2 h and ~4.8 h, so no sane
walltime fit all three. Split apart: the CPU arm finished in 10 minutes on a CPU
node, and each GPU arm became an independent short job.

## A wait-for-service loop cut loose by its timeout

**Every wait-for-a-service loop needs a timeout, and the timeout is a gate.**
Hardware fails in the middle, not politely at the start. A job whose server hung
during multi-GPU collective init — rank 0 logged its NCCL version, rank 1 never
arrived — was cut loose by a 10-minute health check and cost 10 minutes instead
of hanging out its full 8-hour allocation. Its node was drained by staff an hour
later with `Reason="Kill task failed"`, confirming the fault was hardware. An
unbounded `wait until healthy` converts a bad node into a full-allocation loss.

## The poll that matched itself

This ran for a day waiting on a process that had finished within the hour, at no
CPU cost and with no output, which is exactly why nobody noticed. Poll on
something that cannot describe the poller:

## A flush granularity that stopped being fine

The subtle version of this bug is a flush that *was* fine and stopped being
fine. Real case: results were flushed "after every row", where a row was one
twelfth of a job — correct. A later experiment ran **one row per job**, so the
identical code now wrote exactly once, at the very end. The job was killed at
~90% of its final unit and wrote **nothing at all** — including 4.8 GPU-hours of
a *completed* arm that existed only in process memory.

## Staging paid for itself on an unpredicted flaw

**The point of staging is not that the predicted risk materialises.** A real
case: stage 1 was submitted to de-risk one specific thing, that thing turned out
fine, and stage 1 paid for itself anyway by exposing an unrelated flaw that would
have zeroed ~190 GPU-hours across every task in the array.

## A direction read off stage 1, then reversed

Real case: a 12-cell campaign was staged on one cell. That cell produced a clean,
striking number, which was written up the same night as evidence against the
campaign's registered hypothesis — explicitly labelled "one cell, do not
generalise". The full campaign reversed the direction outright.

**The bias is structural, not merely small-n.** You stage on the cheapest,
fastest unit, because that is what makes a smoke test cheap — and cheapest is
systematically the least representative. In that case the staged cell was the
only one of twelve that ever reached the outcome being measured; every other cell
failed to reach it at any budget. Sampling the easiest unit and reading its
result is not a small sample of the campaign, it is a sample of the tail.

## Status notes that recorded submissions, not outcomes

Observed repeatedly in one project: an array marked `PENDING` in the status file
had actually completed three sessions earlier — while later sessions were
already analysing its results. A deferred-defects list was twice wrong about its
own contents: one entry had been fixed long before, another described a defect
that never existed.

## Passages shortened in SKILL.md, kept verbatim

### One resource class per job

**Do not co-locate work with different resource profiles in one job.** Split by
what each part actually needs.

Splitting also buys **queue position**, which is usually the scarcest resource:
several short jobs start far sooner than one long job, and a killed short job
loses less.

**Check that splitting is scientifically neutral before doing it** — confirm the
parts don't share state (seeded RNG constructed per part, no carry-over between
arms). If they do share state, say so and keep them together.

**Splitting a job must also split its output path.** Parts that used to run
sequentially inside one job now run *concurrently*. If they still write the same
results file, you have traded a walltime risk for a lost-update race, and the
loser is silent. Give each part its own output and merge at analysis time — which
is trivial when every record carries its own identifying fields.

### Adapt or abort

When the cluster hands you less than you asked for, there are exactly two
legitimate responses. **The choice is not about how much less you got. It is
about whether the shortfall changes what you are measuring.**

- **Changes only cost** — time, batch size, parallel width, node count.
  **Adapt, and record the adaptation next to the result.** A run that is 40%
  slower measures the same thing. What makes this safe is the record; an
  unlogged adaptation becomes a result nobody can reproduce.
- **Changes what is measured** — a capability the experiment's *definition*
  depends on is missing, ignored, or silently substituted. **ABORT before the
  expensive resource is spent, and never run the reduced version under the
  original name.**

A crashed job costs an allocation. A job that quietly ran a different experiment
costs the allocation *and* poisons the analysis, and you may never find out.

**When unsure which case you are in, ask: if this run completes, will its output
file still deserve the name I am about to give it?** If not, that is the abort
case, however cheap the fix looks and however deep the queue is.

**Gate in this order — cheapest and most fatal first — all before any model
load, server start, or data staging:**

**Every wait-for-a-service loop needs a timeout, and the timeout is a gate.**

**A polling predicate that can match the poller itself never terminates.**
A timeout bounds a loop that is asking the right question slowly; it does not
save a loop asking a question that can never come true. The classic form is
`pgrep -f`, which matches against *full command lines* — including the command
line of the shell running the loop:

**Better still, do not poll for work whose completion is already reported to
you.** A backgrounded command that notifies on exit, or a Slurm dependency
(`--dependency=afterok:$JOBID`), removes the loop entirely. Reserve polling for
state nothing will tell you about, and give the interval a reason: an eight-minute
job does not need a five-second poll.

**One failed task in an otherwise healthy array is usually the node, not your
code.** Check whether the failure is isolated to one host before debugging
anything: `sacct -j <id> -X -o JobID,State,NodeList` next to
`scontrol show node <host> | grep -E 'State|Reason'`. Resubmit that index alone.

Two rules about the gates themselves:

- **Resolve all configuration before starting anything expensive.** Config
  handling is pure variable assignment; a config error should surface in one
  second, not after a 100 s model load on idle accelerators — times every task in
  the array.
- **Gate on what your entry points actually use.** A guard that imports a module
  nothing in the job needs adds a way to abort a job that would have succeeded.
  A gate that produces false aborts is worse than no gate.

### Results must survive a kill

**The flush unit must be strictly smaller than the smallest unit of work a
walltime can kill.** Anything a job finished must be on disk before it starts
the next thing.

- Flush after every unit, not every batch of units.
- **Re-check granularity whenever the job's shape changes.** "Per row" is not a
  property of the code; it is a relationship between the code and the submission.
- Prefer append-only streams for large per-item output — they survive a kill for
  free. Whole-file rewrites do not.
- Ask directly: *if this dies at 90%, what is on disk?* If the answer is
  "nothing", fix that before submitting.
- To see which cells of a resumable or self-resubmitting campaign are done, have each
  chunk call the `dracmon-cell` hook (see `using-drac-clusters`, section on dracmon) and
  export one `DRACMON_CAMPAIGN` so every resubmission reports to the same campaign.

### Stage the campaign

**Never submit the full array first.** Submit one cheap task that exercises the
same machinery, and **write down the stage-2 trigger before stage 1 runs** —
afterwards you will rationalise whatever you see.

A trigger is a checklist with exact commands and a stated failure interpretation:

> Submit the remaining N only if: all smoke tasks `COMPLETED`; the log shows the
> derived config line; **and** both output files exist, each with exactly one
> record and the expected fields. *If only one file exists, the identifier is not
> reaching the code and the real array would clobber itself — fix that first.*

Design the smoke to exercise **the property you are unsure about**, at minimum
scale. Testing tag derivation needs *two* array tasks — one task cannot collide
with anything. Three generations is enough; a hundred proves nothing more.

### Stage 1 validates the pipeline. It is not a preview of the result.

Do not read a scientific direction off the staged unit. Not as a hint, not as
"early evidence", not hedged.

**The bias is structural, not merely small-n.** You stage on the cheapest,
fastest unit, because that is what makes a smoke test cheap — and cheapest is
systematically the least representative. In that case the staged cell was the
only one of twelve that ever reached the outcome being measured; every other cell
failed to reach it at any budget. Sampling the easiest unit and reading its
result is not a small sample of the campaign, it is a sample of the tail.

- Report stage 1 as **"the pipeline works"**, never as "early results suggest".
- Hedging does not license the inference. "One cell, do not generalise" attached
  to a directional claim is still a directional claim.
- If you catch yourself describing a stage-1 number as a *finding* rather than as
  a *check*, that is the tell.

### Derive identifiers

**If N concurrent tasks each need a unique output path, compute it from the
array index.** Hand-writing more than a couple of tags is how a typo silently
destroys a result that took hours — undetectable downstream, because the file
exists and looks fine.

- **Out-of-range must raise, never wrap.** Modular arithmetic turns an oversized
  `--array` back onto cell 0's tag — reintroducing exactly the collision the
  derivation exists to prevent.
- **`eval "$(cmd)"` discards `cmd`'s exit status.** Capture into a variable and
  test it, or a refused index yields an empty `eval`, leaves the variables at
  their unnarrowed defaults, and runs the *whole grid* under one tag.
- **Echo the resolved mapping**, so a log can be traced back to its task.
- Put the index arithmetic in a tested function, not inline in the batch script.

### Verify tracked state

**Status notes record what was *submitted*, and nobody goes back when it lands.**
Re-verify against the cluster at the start of every session before acting on
anything written down.

Then confirm the *artifacts*, not just the exit code: correct record count,
expected fields, the metric you think you measured. `COMPLETED` means the script
exited 0, not that it did what you meant.

### Red flags — stop and check (original multi-line items)

- About to run a loop, a parse, or a plot over ssh → that is a login node
- About to set `--time` from a number you did not measure at this configuration
- About to apply one unit's measured cost to units you did not measure — name the
  most expensive one and justify it, or measure per stratum
- About to carry a per-unit rate from another cluster, or from your laptop, onto
  the machine you are submitting to → that is an estimate, not a calibration
- Two measurements agree and you are treating that as confirmation → ask what
  they have in common; if it is "both are not the machine I am about to use",
  they corroborate each other and nothing else
- Writing a `wait until ready` loop with no timeout
- Writing a `pgrep -f`/`ps | grep` poll whose pattern matches the polling shell
  itself, so the loop cannot terminate at all
- About to submit >2 tasks of untested machinery → smoke one first
- Cannot answer "if this dies at 90%, what is on disk?"
- About to hand-write a third unique output tag
- A required capability is unavailable and you are considering continuing anyway
  → ask whether the output would still deserve its name. If not, **abort; a
  wrong result is worse than no result**
- About to justify staying on a login node with a runtime you have not measured
  → the estimate that lets you stay is the one you are least entitled to trust
- About to describe a stage-1 number as a finding rather than as a check → it is
  the cheapest unit, not a small version of the campaign
- Writing "early results suggest" about anything less than the full grid
- About to report progress from a status file you have not re-verified this session
- About to call a job successful because it exited 0

