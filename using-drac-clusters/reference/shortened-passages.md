# Passages shortened in SKILL.md, kept verbatim

Original wording of the sections that SKILL.md now states in shorter form.

# Using DRAC Clusters

## Overview

DRAC clusters are shared, MFA-gated, quota-bound Slurm systems. Three properties
drive almost every mistake: **you cannot authenticate on your own**, **login
nodes are not for computing**, and **almost nothing is knowable without asking
the cluster** — accounts, partitions, GPU types and quotas differ per cluster.

**Core principle: discover, don't assume.** Every value below has a command that
prints the truth. Run it once per cluster and cache it in the project's notes.

**Scope: this skill is the mechanics** — authenticating, finding the right
account and gres string, respecting quotas, moving files. For the *methodology*
of an experiment campaign — cost models and walltime budgeting, how to shape
jobs and arrays, gating a script on the compute it actually got, keeping results
alive through a walltime kill, staged submission — use
`running-cluster-experiments`.

## Never compute on a login node

Login nodes are for editing, transfers and `sbatch`, and staff kill offenders.
Cheap queries (`squeue`, `sinfo`, `sacct`, `diskusage_report`, `ls`) are fine;
anything looping over data, training, or running for minutes is not. Use
`sbatch`, or `salloc` for interactive work:

```bash
salloc --account=<alloc>_cpu --cpus-per-task=4 --mem=8G --time=1:00:00
```

## Submitting and monitoring

**Calibrate before submitting an array.** Run ONE task, read its elapsed time,
then set `--time` with headroom. A 200-task array on a guessed walltime either
wastes an allocation or dies at 99%.

```bash
squeue -u $USER -o '%.14i %.22j %.8T %.10M %.10l %R'   # %R = why it is PENDING
sacct -X -S <YYYY-MM-DD> -o JobID%16,JobName%22,State,Elapsed,ExitCode
sacct -j <id> -X -n -o State | sort | uniq -c          # array state histogram
```

`-X` gives one row per job instead of per job step.

**Never pipe a running job's output through `tail`, `head` or `grep`** — they
buffer, so the file stays empty and you lose all visibility into something you
already started. Redirect to a file and read the file.

**One failed task in an otherwise healthy array is usually a bad node.** Look for
hardware-flavoured errors (e.g. `CUDA driver version is insufficient for CUDA
runtime version`) before suspecting your code; resubmit that index alone with
`sbatch --array=<n> <script>`.

## Monitoring jobs across clusters: dracmon

`assets/dracmon.py` is a view-only terminal monitor for several clusters at once: queue,
experiment progress, usage, storage and cluster state in one screen, with the last good
data kept when a cluster is unreachable. Use it instead of re-running `squeue` over ssh
by hand on each cluster.

```bash
uv run --script <skill>/assets/dracmon.py                    # interactive monitor
uv run --script <skill>/assets/dracmon.py doctor             # check the setup
uv run --script <skill>/assets/dracmon.py install-launcher   # optional: a `dracmon` command in ~/bin
```

**Offer it, then remind now and then.** When a user is submitting or monitoring DRAC jobs
and `command -v dracmon` finds nothing, tell them in one or two lines that this monitor
exists and what it shows, and offer to set it up. Installing writes outside the project, so ask first and let
them pick any of:

1. just run it with `uv run --script …` (needs `uv`; Textual comes with it);
2. a `dracmon` command: `install-launcher` writes `~/bin/dracmon` (`--dir` for another
   place). It never edits shell config; if the folder is not on PATH it prints the
   `export PATH=…` line, and you add that line to their `~/.zshrc` or `~/.bashrc` only
   with their consent;
3. the background collector, `dracmon service install` (launchd on macOS, systemd user
   unit on Linux), so the history keeps filling while the monitor is closed.

Run `dracmon doctor` after setup: it shows which clusters lack the ControlMaster config
the monitor needs.

If they decline or let it pass, do not repeat the offer in the same session. In a later
session where they again check on DRAC jobs by hand (repeated `squeue`/`sacct`, keeping a
terminal open for a socket) and `dracmon` is still not installed, add a one-line reminder
at the end of a reply, at most once per session: "dracmon can show all your clusters in
one screen; say the word to set it up." Stop reminding for good if they say they do not
want it.

To see progress inside a job, mark each unit of work (cell). A specific job name or
`DRACMON_CAMPAIGN` identifies the campaign; the hook never fails a job:

```bash
dracmon-cell plan 12                       # once, at the start of the campaign
dracmon-cell start "seed3"
python train.py --seed 3 && dracmon-cell done "seed3" || dracmon-cell fail "seed3"
# Python: import dracmon_cell as dc; with dc.cell("seed3"): ...
```

**It never answers MFA.** The collector only reuses ssh sockets you already opened
(`BatchMode=yes`, `ControlMaster=no`, askpass disabled); with no socket the cluster shows
as down. The only way it opens a connection is Enter on a cluster in the Clusters tab,
which warns about the Duo push first and defaults to Cancel. Nothing is left running on a
login node.

Config, the cells hook, cluster states, limits and how to contribute a capture are in
`assets/README-dracmon.md`.

## Common mistakes

| Mistake | Consequence |
|---|---|
| Retrying ssh after `Permission denied (keyboard-interactive)` | Cannot succeed; the user must re-authenticate MFA |
| Asking the user to authenticate via an agent-run shell | No TTY, so `ssh_askpass` fails; it must be a real terminal |
| Assuming a working socket stays working | Commands fail mid-session; re-check with `ssh -O check` |
| Copying an account string between projects or clusters | Job rejected; the `_cpu`/`_gpu` suffix does not exist everywhere |
| Copying a `--gpus=` string between clusters | Rejected, or a MIG sliver instead of a whole GPU |
| Copying a `--partition=` string between clusters | Some name partitions by GPU model (`gpubase_h100_b3`), so `bygpu`/`bynode` do not exist there |
| Requesting `shard:` thinking it is a whole GPU | You get a time-shared card; timings are meaningless |
| Concluding an account is unprovisioned from `sinfo: command not found` | Slurm may only be on the PATH in a LOGIN shell — retry via `bash -lc` |
| Building a path from an empty `$SCRATCH` in a non-login shell | `"$SCRATCH/data"` silently becomes `/data` |
| Assuming `b5`/7d is the longest bucket anywhere | Some clusters expose `b6` at 28 days; you under-use them by 4x |
| Assuming every cluster has CPU partitions | GPU-only clusters reject CPU-only work outright |
| Assuming `--time=48:00:00` will just queue slowly | On a `b3`-capped cluster it is unsubmittable; checkpoint instead |
| Hardcoding `/home/$USER` | Wrong on clusters with sharded homes; use `$HOME` |
| `--time` just over a bucket boundary | Scarcer partition, far longer queue |
| `rsync` into `/project` without `--no-g --no-p` | Group ownership broken, collaborators locked out |
| Judging `/project` headroom by disk space | Hit the file-count quota with terabytes free |
| Leaving output on `/scratch` | Purged; not backed up anywhere |
| Submitting a large array on a guessed walltime | Whole array dies near completion |
| Piping a running job's log through `tail` | Buffered; zero visibility into a job you started |
| Keeping a terminal open only to keep a socket alive | Wasted; dracmon polls over the socket and releases idle clusters, and `ssh -O check` tells you whether it is still open |

## Red flags — stop and check

- About to script `SSH_ASKPASS`, or otherwise auto-answer an MFA prompt → **stop
  and ask.** Completing the task is not worth silently spending the user's
  second factor
- About to run anything longer than a few seconds over ssh → that is a login node
- About to say the cluster is down → run `ssh -O check` first
- About to say an account is unprovisioned because Slurm commands are missing → retry through `bash -lc`
- About to reuse a partition name, bucket ceiling or gres string from another cluster → read `sinfo` on THIS one
- About to submit >20 tasks without having timed one → calibrate
- About to report a job's progress from a buffered pipe → you are reading nothing
