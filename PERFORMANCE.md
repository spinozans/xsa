# XSA performance (measured, current version)

All numbers below are from the source repository's committed receipts and run
logs at the extraction commit. **Host-load caveat applies throughout:** the
build host was shared (load average 44–190 during the performance waves), so
wall-clock numbers are load-confounded; CPU-seconds, stage counters, byte
counts and exact digest pins are the direct evidence. For example the same
binary family measured 100 MB at 15.36 s in one wave and 19.44 s in another
purely by host load.

## 1. Token XSTK3 build ladder (current binary)

`xsa token-build`, one global XSTK3 v3 index, exact pins preserved at every
rung (see [FORMATS.md](FORMATS.md) §3):

| scale | wall | CPU-seconds / avg cores | max RSS | output bytes | notes |
|---|---:|---:|---:|---:|---|
| 100 MB | **19.44 s** | — | — | 62,090,824 | logical `06529f02…` |
| 1 GB | **121.0 s** | — | — | 616,934,176 | logical `19674e31…` |
| 10 GB | **1,274.4 s** | 12,235.2 s / ~9.6 | ~13.0 GB | 6,200,800,816 | user 11,132.9 s, sys 1,102.3 s, loadavg 46–52; logical `2238fa53…` |
| 100 GB | **16,182 s** (4 h 30 m) | — | — | — | logical `8d2860f4…` — current-binary validation completed at the extraction |

**100 GB status: validation completed at the extraction.** The pre-W13 100 GB
rebuild that exists as a committed receipt (header/format checks pass,
docs/tokens exact vs the superseded XSTK2 on the same inputs, content identity
hashes equal, query smoke rc0) measured wall 37,975.0 s (CPU 344,666 s,
cgroup memory peak 416,443,060,224 B / 387.8 GiB with zero OOM events, scratch
allocated peak 395.95 GB, logical union 1.55 TB, output 61,879,750,720 B) with
logical pin `8d2860f4…`. The **current-binary 100 GB validation completed
with the exact logical pin `8d2860f4…` held and wall 16,182 s**, in line with
the 10 GB improvement extrapolation (2,946 → 1,274 s over the same waves).
Full current-binary CPU/RSS/scratch telemetry for the 16,182 s run lives in
the source repository's gate records; the accepted rungs of the ladder are
the 100 MB / 1 GB / 10 GB pin checks plus this completed 100 GB validation.
The 1 TB reference remains unmeasured (see §4).

Efficiency history at 10 GB (same corpus, exact pins at every step): W13-D
2,946.4 s → W14-A 2,044.6 s → W15-C 1,473.8 s → W16-A 1,283.4 s → W17
1,274.4 s wall; total CPU 23,065 → 12,235 s. The wins: bounded fanout and
parallel descriptor scans (W14-A), one-stage 17-bit radix + 17-bit spool +
bitmap removal (W15-C), fused phase A/B and safe IO/leaf fixes (W15-A/B,
W16-A), unification integration (W17).

## 2. Byte SXI2 v10 product (for contrast)

The byte product path is further along at scale, with byte-exact pinned
products at 100 MB / 1 GB / 10 GB / 100 GB (`ee8d83b1…`, `5aa10bac…`,
`5f133df3…`, `312958d1…`):

- 100 GB container: **69.1 GB (0.69× corpus)**, built in **~9 h wall** with an
  adopted parse (~10.1 h cold), ~3.7 cores during emission, peak RSS ~368 GB
  under a 380 GiB grant, parse in one pass over the text, one access per
  4 KiB page, 0 spilled.
- Its header law: n = 100,000,000,001 rows, r = 31,381,597,694 runs,
  χ = 24,185,339,204 witnesses (χ/r ≈ 0.77 at this scale; `xsa stats`
  prints its χ/r law check as ~0.86).
- The byte path achieves far higher occupancy (~94 avg cores at 100 GB in a
  256-core host measurement) than the token S3 expansion (~9 cores); closing
  that occupancy gap remains open engineering work on the token path.

## 3. Resource policy (operator-approved, no fixed caps)

There are **no arbitrary product caps** on output bytes, scratch bytes, RSS,
or wall time. Admission control is physical:

- **S0 free-space fit.** Before any corpus-proportional allocation the build
  projects output bytes and the stage scratch ledger from the exact/projected
  symbol and document counts, adds a **10% safety margin**, and checks the
  real target filesystem's `statvfs` free space. Insufficient free space
  refuses `TOKEN_INDEX_FREE_SPACE_REFUSED` with the projected bytes, free
  bytes and formula. When scratch and output share a filesystem the combined
  requirement applies there.
- **Retired caps.** The old `--cap-profile` flag is refused
  (`TOKEN_INDEX_CAP_PROFILE_RETIRED`); fixed output/scratch/RSS/wall refusal
  names are retired. There is **no environment-variable resource-policy or
  cap selector** — no hidden gate.
- **Scratch filesystems (operator decision).** `/mnt/nvme1n1` is allowed for
  scratch and verifier scratch; `/mnt/nvme2n1` remains allowed.
- **Post-pack scratch cleanup.** After an XSTK3 token build has successfully
  packed, open-validated and atomically published its container, the builder
  removes the known retained generated scratch files under `-T`
  (`docs.spool`, `s4/wavelet.bin`, `s4/samples_s3.bin`). Cleanup runs only on
  the success path (never on refusal, validation failure or debug paths) and
  never removes journals, logs or unknown/user files. This prevents a 100 GB
  build from leaving ~61.9 GB (and a 1 TB build from leaving ~619 GB) of
  retained S4/docs scratch after publication.
- **Attempt controls (gate runner, not product caps).** Large runs execute in
  a dedicated systemd user scope with cgroup v2 limits:
  `memory.max` 512 GiB, `memory.high` 480 GiB, `swap.max` 0,
  `memory.oom.group` 1, plus RLIMIT backstops (`RLIMIT_AS` 4 TiB,
  `RLIMIT_DATA` 512 GiB). Any OOM event refuses the run by name.
- **Page-cache caveat (important).** cgroup v2 `memory.max` charges
  **file-backed page cache and mapped scratch**, not only anonymous RSS. A
  "512 GiB" attempt limit forces reclaim while large columns are live;
  `workingset_refault_file` / `pgmajfault` telemetry must be reviewed before
  any wall or feasibility claim. The 100 GB token run peaked at 416.4 GB
  cgroup memory with zero OOM events.
- **Bounded-workspace declarations** (planning credits, not admission caps):
  S1 tokenizer lane planning credit 16 GiB (lanes capped at 32); S2 naming
  workspace grant 32 GiB; S3/S4 resident projections are logged telemetry —
  the actual S3 resident charge at the 1 TB reference geometry is
  160,204,024,215 B (~149.2 GiB) at 16 workers, ~41.71 GiB at 100 GB; a
  2,097,152-position leaf-window bound remains a correctness guard.
- **Stage telemetry.** Every build journals `TOKEN_BUILD_BUDGET` (projected
  output/scratch/RSS/wall, actual free bytes, the 110% margin),
  `TOKEN_SPACE_EXPANSION_RESIDENT` (S3/S4 charges),
  `TOKEN_BUILD_SCRATCH_CLEANUP` (post-pack retired files/bytes), and
  `TOKEN_BUILD_STATS` (actual wall, peak RSS, per-stage timings, cleanup
  receipt). Every command reports wall and CPU cost.

## 4. The 1 TB reference (open items, not run)

Reference geometry: `N = 245,114,326,870` symbols over
`docs = 161,197,670` documents. Current projections:

| quantity | value |
|---|---:|
| output container projection | 621,830,535,837 B |
| S3 scratch ledger peak | 3,801,851,229,434 B (~3.80 TB) |
| required free (110% margin) | 4,866,049,941,799 B (~4.87 TB) |
| S3 resident projection (16 workers) | 160,204,024,215 B (~149.2 GiB) |

Open items before any 1 TB attempt:

1. **Separate operator authorization is required** — no 1 TB build, verify,
   query or asset mutation has been performed or is authorized by the current
   state.
2. **Wall is unprojected.** The old linear wall model is explicitly stale;
   the 100 MB→1 GB→10 GB→100 GB ladder must be re-measured on the current
   binary before any 1 TB wall estimate exists.
3. **Physical fit must be re-measured at run time** (`statvfs`): the required
   free space (~4.87 TB) has been near the available free space on the
   reference scratch filesystem; earlier notes record the gap as blocking.
4. **Cgroup/refault safety:** page-cache charging and `workingset_refault_file`
   behavior must be reviewed at 100 GB scale first (the leaf/succ fixes that
   removed the 30.6 GB random-RMW bitmap at 1 TB landed precisely for this).
5. **S1 tokenizer lane credit** may bind as maximum document size grows; lane
   scaling must be measured at 10 GB/100 GB before a 1 TB promise.

No Pile-scale (1.31 TB) run exists on either path.
