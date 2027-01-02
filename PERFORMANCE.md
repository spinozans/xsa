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
| 100 MB | **15.81 s** | 157.9 s / ~9.8 | 2.33 GB | 62,090,824 | W22; logical `06529f02…` |
| 1 GB | **90.24 s** | 1,047.6 s / ~11.6 | 4.25 GB | 616,934,176 | W22; logical `19674e31…` |
| 10 GB | **1,221.2 s** | 12,314.9 s / ~10.1 | ~13.0 GB | 6,200,800,816 | W22; user 11,068.5 s, sys 1,246.4 s, loadavg 40–44; logical `2238fa53…` |
| 100 GB | **16,182 s** (4 h 30 m) | — | — | — | pre-W22 current-binary validation at the extraction; logical `8d2860f4…` |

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

W22 (P0 execution-only instrumentation + safe P1 low-risk wins) held the
exact pins at every rung. Stage breakdown measured at 10 GB (1,221.2 s wall;
a repeat of the same stage path under the shared host measured 1,191.3 s,
so wall remains load-confounded): tokenize 285.6 s (16 lanes; worker lane
busy time 4,495.8 s, serial push_doc 39.3 s), S1 finish 19.3 s (overlapped
sequence SHA 19.1 s, parallel Q.ids write 3.6 s, tape adoption 0.8 s), S3
prelude 7.8 s (inverse/succ 0.9 s, occ index 6.9 s), 64 S3 layers (desc scan
1.9 s, route 264.5 s, fused 482.3 s, stitch 0.1 s, leaf-sort sum 1,005.4 s
across workers), S3 final merge 24.7 s (descriptor scan 7.3 s, merge 6.0 s,
pipelined BWT hash active 15.7 s with 11.2 s tail, lazy spool FD cache
capped at 128 FDs; process FD high-water 172), S4 77.8 s (wavelet 32.1 s,
member validate 7.3 s, decode 25.7 s, verify 12.7 s, background member hash
4.4 s), pack 11.1 s, open validation 11.1 s overlapped with the post-build
bound-input rehash, and the remaining input-mutation/cleanup work.

The safe P1 wins in W22: S1 condvar chain wakeups (`notify_one`, no
thundering `notify_all`), parallel reverse `Q.ids` write and parallel
Q-column boundary validation with exact chunk counts/final-symbol carries
(bounded lanes capped at 32; the 100 GB-shaped 64-lane request charges
16.47 GB <= 16 GiB credit), overlap of the S1 sequence SHA with Q.ids
write/adoption, parallel rank-block fine-grained S3 final merge with a
pipelined in-rank-order BWT digest and a bounded lazy spool FD cache
(replacing the upfront 3*spools open), background wavelet/samples member
digests overlapped with S4 decode/verify, reuse of the packed container's
incremental `summary.file_sha256` instead of re-hashing the published
output, and post-build bound-input rehash overlapped with open validation.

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
  receipt). W22 adds execution-only telemetry (never output bytes or logical
  digest): `TOKEN_SPACE_EXPANSION_PRELUDE`, per-layer
  `TOKEN_SPACE_EXPANSION_LAYER` (kind/depth/records/groups/blocks and
  desc-scan/route/fused/stitch/leaf-sort timings), extended
  `TOKEN_SPACE_EXPANSION_MERGE` (hash pipeline tail, lazy spool FD-cache
  counters, FD high-water), S4 wavelet/validate/decode/verify/member-hash
  timings in `TOKEN_BUILD_STATS`, S1 `TOKEN_BUILD_S1_STATS` /
  `TOKEN_BUILD_S1_EMITTER` / `TOKEN_BUILD_S1_FINISH` subpass timings,
  `TOKEN_BUILD_INPUT_CHECK`, an `execution_timing` journal record, and
  `fd_high_water` in `TOKEN_BUILD_STATS`. Every command reports wall and CPU
  cost.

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
