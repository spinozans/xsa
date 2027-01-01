# MACHINE_LAW — the sequential-access law

A law of the abstract machine, not of one host. Every phase of a build and
every structure the container carries must be touched in its **storage
order**, or it pays random-page costs that grow with the working set and
eventually make the phase infeasible.

## The law

> A structure touched in an order that is not its storage order costs
> **~0.6 ms per 4 KiB page** at scale, regardless of sequential bandwidth.
> A phase that can scan sequentially costs its bytes divided by bandwidth.
> The difference is one to two orders of magnitude, and it is the
> difference between hours and days at Pile scale.

## Measured evidence

| observation | number |
|---|---|
| random bit-RMW into a bitmap | 5.8 ns @ 8 MB · 71 ns @ 128 MB · 492 ns @ 1.25 GB · 1,349 ns @ 4 GB |
| χ bitmap in a 100 GB build (baseline) | `n/8` = 12.5 GB, one random RMW per row, ~2.1 µs/row — the shape this law forbids |
| χ witness gather in a 100 GB build | measured as forward page fills (23.8 M pages), not random faults; the permuted costs were the dictionary/reference lookups |
| container build share of the 100 GB wall | 89–93 % at every scale measured |
| naming sort share of the same wall | 0.8–1.5 % |

The largest single costs ever measured in the pipeline — the vocab gather and
a permuted witness bitmap — were both *paged random access*, not compute and
not sequential bandwidth. The phases that scan sequentially (parse, BWT runs,
document starts, anchors, run samples) are cheap and stay cheap as the corpus
grows. This is why the current design carries the BWT predecessor inside the
sequential route sweep, packs spool symbols in rank order, and proves
permutation completeness structurally instead of touching a bitmap at random.

## How to recognise a violation

1. The structure is indexed by something other than the order the stage
   visits rows/records: text position while rows arrive in rank order;
   offsets in lexical-ID order while they live at scattered file offsets;
   hash lookups into a file.
2. Its size grows with the corpus while the access order stays permuted:
   bitmap `n/8`, vocab at ~1.36 × raw, anchors per run/64.
3. Cost per unit grows with the working set: ns/touch tracks the
   bitmap-size curve above instead of staying flat.
4. The journal shows a large time in a stage whose record count is small, or
   a per-row cost that rises between scale rungs.

## The replacements (all byte-identical by construction)

| shape | where | why it is sequential |
|---|---|---|
| **range buckets** | a set of positions/offsets that must be output sorted | append to bucket *i* by storage range, sort each bucket in RAM, emit in order: writes, reads and output are all sequential |
| **two-pass by storage order** | gather by arbitrary offsets (vocab) | pass 1 scans the source sequentially and records (target slot, source offset); pass 2 walks targets in slot order — or invert it: scan once, write to bucketed targets |
| **sort-then-scan** | any permuted join | materialise (key, value) pairs, external-sort by target address, write the destination sequentially |
| **chunked explicit IO** | any pass over a non-resident extent | pread/pwrite in MiB blocks, depth-first so each record is fetched once (measured 2.83× over page-granular mmap) |

## Standing rule

No stage may be promoted, no default changed, and no "faster" claim accepted
unless the audit for this law has been run on it: **what structure does it
touch, in what order, and what is the page-touch count at Pile scale?** Every
replacement must pass the byte-identity gate — the same container digest as
the pin, compared member by member — before it is considered correct.
