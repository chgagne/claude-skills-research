# Cluster differences, measured

Moved word for word from SKILL.md. Per-cluster tables, measurements and the reasoning behind the discovery rules.

## Discover the cluster, don't assume it

| What | Command |
|---|---|
| Which cluster am I on | `echo $CC_CLUSTER` |
| **Accounts you may charge** | `sacctmgr -n show assoc user=$USER format=Account%30 \| sort -u` |
| Partitions and their time caps | `sinfo -h -o "%P %l" \| sort -u` |
| GPU models actually present | `sinfo -h -o "%G" \| sort -u` |
| Quotas (space **and file count**) | `diskusage_report` |
| Your fairshare / why you are queued | `sshare -U -u $USER -o Account,RawUsage,LevelFS` |
| Job efficiency after it finishes | `seff <jobid>` (absent on some clusters — fall back to `sacct -j <id> -o Elapsed,MaxRSS,TotalCPU`) |

### How much actually varies — six clusters, same day, same user

This is why the principle is "discover, don't assume". Every value below was read
off the cluster with the commands above; none is inferred from another cluster.

| | Narval | Rorqual | Fir | TamIA | Killarney | Vulcan |
|---|---|---|---|---|---|---|
| Account | `def-x_cpu`/`_gpu` | `def-x_cpu`/`_gpu` | `def-x_cpu`/`_gpu` | **`aip-x`**, no suffix | **`aip-x`**, no suffix | **`aip-x`**, no suffix |
| Max walltime | 7d (`b5`) | 7d (`b5`) | **28d (`b6`, CPU)**; 7d GPU | **24h (`b3`)** | 7d (`b5`) | 7d (`b5`) |
| GPU partitions | `bygpu`+`bynode` | `bygpu`+`bynode` | `bygpu`+`bynode` | **`bynode` only** | **`gpubase_<model>_bN`** | `bygpu`+`bynode` |
| CPU partitions | yes | yes | yes (+`cpularge`) | yes | **none — GPU-only** | yes |
| GPU gres | `gpu:a100`, MIG `a100_3g.20gb` | `gpu:h100`, MIG `nvidia_h100_…_3g.40gb` | `gpu:h100` ×4, same MIG names | `gpu:h100` ×4, `gpu:h200` ×8 | `gpu:h100` ×8, `gpu:l40s` ×4 | `gpu:l40s` ×4 **+ `shard:l40s:16`** |
| `/home` | 50 GB / 500K | 50 GB / 500K | 48 GiB / 500K | **25 GiB / 250K** | 50 GiB / 500K | 50 GiB / **105M files** |
| `/scratch` | 20 TB | 20 TB | 19 TiB | **2 TB** | **500 GiB** | 5 TiB / **11G files** |
| `$HOME` | `/home/<u>` | `/home/<u>` | `/home/<u>` | **`/home/<l>/<u>`** sharded | `/home/<u>` | `/home/<u>` |
| `seff` | yes | yes | yes | **absent** | absent | yes |
| Slurm in non-login shell | yes | yes | yes | yes | **NO — needs `bash -lc`** | yes |

Three of those cells contradict what a reasonable person would generalise from
the first three columns, and each is its own trap:

**Time buckets do not stop at `b5`.** General-purpose clusters may expose `_b6`
at **28 days** for CPU, and `preempt` partitions running to 122 days. Reading
"`b5` = the maximum" off one cluster under-uses another by 4x. Conversely an AI
cluster may stop at `b3`. **Always read `sinfo -h -o "%P %l"`.**

**Partitions are not always named `bygpu`/`bynode`.** At least one cluster names
them **by GPU model** — `gpubase_h100_b3`, `gpubase_l40s_b3` — so a script that
greps for `bygpu` finds nothing and a `--partition=gpubase_bynode_b3` copied
across is rejected outright. On such a cluster you select hardware by partition,
not only by `--gpus=`.

**Some clusters have no CPU partitions at all.** A GPU-only cluster will reject
CPU-only preprocessing, so the "run it in `salloc` instead of on the login node"
advice has nowhere to land there — stage that work on a different cluster.

**Fractional GPUs come in two unrelated flavours.** MIG slices appear in the gres
string as `_1g.` / `_3g.` variants; **`shard:`** is Slurm's *time-sharing* of a
whole GPU (e.g. `shard:l40s:16` = 4 shards per card). Requesting a shard gives
you a card shared with other jobs, not a partitioned one — fine for small
inference, wrong for a benchmark you intend to time.

**Inode quotas differ by four orders of magnitude** — 250K on one cluster against
105M on another, because they are not the same filesystem. A pipeline that is
fine on one will wedge a group's quota on another.

### Some clusters set up Slurm only in a LOGIN shell

On most clusters `ssh <cluster> 'sinfo'` just works. On at least one it does not,
and the failure is loud in a misleading way:

```
bash: line 1: sinfo: command not found
bash: line 2: sacctmgr: command not found
```

with `$CC_CLUSTER`, `$SCRATCH` and `$PROJECT` all **empty**. The cluster is
fine — the Slurm binaries and site environment come from the login profile, and
a non-interactive `ssh <host> 'cmd'` never sources it. Every diagnostic you would
reach for to check whether the cluster is healthy fails at once, which reads
exactly like a broken or half-provisioned account.

**Fix: force a login shell.**

```bash
ssh <cluster> 'bash -lc "sinfo -h -o \"%P %l\" | sort -u"'
```

**Never conclude an account is unprovisioned from `command not found`.** Retry
through `bash -lc` first, and note per cluster whether it is needed — it changes
how every scripted command against that host must be written, including the ones
inside your job-submission wrappers. An empty `$SCRATCH` is especially dangerous:
a path built as `"$SCRATCH/data"` silently becomes `/data`.

**Accounts often but NOT always carry a resource suffix** (`<alloc>_cpu`,
`<alloc>_gpu`). Where they do, requesting a GPU under `_cpu` fails and CPU work
charged to `_gpu` burns a scarcer allocation. Where they don't (AI clusters using
`aip-` allocations), one account covers both. Always run `sacctmgr`; never copy an
account string between projects *or clusters*.

**Never construct user paths — use `$HOME` and `$SCRATCH`.** Some clusters shard
both by first letter, and the constructed form does not merely differ, it does
not exist:

```
narval/rorqual   HOME=/home/$USER         SCRATCH=/scratch/$USER
tamia            HOME=/home/<u>/$USER      SCRATCH=/scratch/<u>/$USER

                 where <u> is the first letter of your username
```

`ls /scratch/$USER` on TamIA returns `No such file or directory`. (`$PROJECT` is
not set on any of them — get the project path from `diskusage_report` or `ls
/project/`.)

**GPU gres strings are NOT consistent across clusters — always read them from
`sinfo -h -o "%G"`.** Two clusters, same year, same generation of hardware:

```
narval    gpu:a100  gpu:a100_1g.5gb  gpu:a100_3g.20gb          # short MIG names
rorqual   gpu:h100  gpu:nvidia_h100_80gb_hbm3_1g.10gb          # fully-qualified
```

A `--gpus=` string copied from another cluster's job script fails, and MIG slices
(the `_1g.` / `_2g.` / `_3g.` variants) are fractional GPUs — request one by
accident and you get a sliver of a card. Ask for a whole GPU explicitly.

**Time buckets decide your queue.** Partitions are binned by walltime: `_b1` ≤3h,
`_b2` ≤12h, `_b3` ≤24h, `_b4` ≤3d, `_b5` ≤7d. Asking 13h instead of 12h moves you
to a scarcer partition and can cost days of waiting — **round `--time` down into a
bucket**.

**How FAR the buckets go is a hard cap that differs per cluster.** General-purpose
clusters run to `b5` (7 days); AI clusters may stop at `b3`, making **24h the
maximum job length** — a 48h job is not slow to schedule there, it is impossible,
and long work must checkpoint and requeue. Always check:

```bash
sinfo -h -o "%P %l" | sort -u        # the authoritative bucket list
```

## Filesystems: file COUNT is the quota that bites

| | Purpose | Backed up | Watch |
|---|---|---|---|
| `/home` | code, configs | yes | small (~50 GB), low file cap |
| `/project` | shared datasets, results | yes | **file-count quota, often ~500K** |
| `/scratch` | large, regenerable, in-flight | **no** | **purged** (commonly 60 days) |

Space is rarely the limit; **inodes are** — millions of small files wedge a
group's `/project` while it looks half empty. Put re-fetchable data and
high-file-count output on `/scratch`.

**Copying into `/project` must preserve group ownership:**

```bash
rsync -a --no-g --no-p --stats src/ <cluster>:/project/<group>/<user>/<proj>/src/
```

Without `--no-g --no-p`, rsync imposes local ownership and breaks the setgid
group inheritance `/project` relies on, locking out collaborators. This fails
silently — verify after every transfer:

```bash
ssh <cluster> "cd <projdir> && find . -type f ! -group <group> | wc -l"   # must print 0
```

Use `--stats`, not `--info=stats1`, for a summary that prints reliably.
