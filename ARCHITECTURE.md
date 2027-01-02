# XSA architecture (current version)

XSA is one machine for building suffix-array systems over alphabets of any
type. This document describes the machine as it stands at the extraction
commit: the generic core, the two shipped artifact adapters (token XSTK3 v3,
byte SXI2 v10), the query interfaces, and the state of byte/token
unification.

```
generic front-ends          byte reader | tokenizer | arbitrary integer tape
        |
        v
SymbolTape + DocumentTable  one tape of integer symbols; documents as
        |                   contiguous ranges; boundaries are metadata
        v
shared PFP recursive         parse -> phrase IDs in lexical order ->
parse/lift (S2)              rank suffixes of the ID tape; induce levels
        |                    back down (the lift)
        v
S3-LAYERFLAT owned-offset    MSD prefix-radix refinement of parse-owned
prefix-radix expansion (S3)  offsets into the full suffix permutation
        |
        v
ordered suffix/BWT/SA       one rank-ordered record stream: per-row
records (GOR v1/v2)          position, BWT predecessor, optional exact LCP
        |                   and prefix columns
        +----> XSTK3 v3 adapter (token)  global C/wavelet/SA members
        +----> SXI2 v10 adapter (byte)   runs, chi, anchors, m20 trie
        v
query interfaces             count / locate / mem / context / next-token /
                             batch extraction / online serve
```

## 1. The generic core

### 1.1 SymbolTape, DocumentTable, and the one-path principle

Everything the engine sees is a **`SymbolTape`**: a length-`n` sequence of
integer symbols over a declared **`Alphabet`** (`sigma`, content range,
wavelet `levels`, packing `word_bits`), plus a **`DocumentTable`** of
contiguous document ranges in the tape's coordinate space. The engine always
expands suffixes of

```
Q = rotate_left(reverse(S), 1)
```

where `S` is the order the front-end presents. **There is one path**: no
runtime orientation flag, no alphabet threshold, no codec chooser, no scale
switch, no second ordering algorithm. Front-ends *declare* their presentation:

| front-end | presented `S` | engine `Q` | what the BWT predecessor means |
|---|---|---|---|
| token (XSTK3) | `T_codes ++ [END]` | `reverse(T_codes) ++ [END]` | the forward **next** token after a context — next-token FM histograms |
| byte (virtual-END) | `reverse(T_codes) ++ [END]` | `T_codes ++ [END]` | canonical **forward byte suffix order** of `T ++ [END]` — SXI2's order |

Opposite presentations through the same engine are a declared adapter fact,
not a machine mode. The shipped `Alphabet` instances are `byte_virtual_end256`
(sigma 256, 8 levels, `word_bits = 8`) and the token alphabets (sigma
100,279 / 100,280, 17 levels, `word_bits = 17`) — and the `Alphabet` type
itself is generic: any integer alphabet with a declared width works the
same way.

**NO-CROSS:** document boundaries clamp query and context only. They never
insert ordering symbols, split suffixes, clip LCPs, or change suffix order.
The stored order is always over one finite tape with one virtual END.

### 1.2 Word-width/range orthogonality

Two independent knobs are often confused; the machine keeps them orthogonal:

- **Word width** (`word_bits`) belongs to the *alphabet*. It sets the radix
  digit width, the packed-symbol width of scratch and spool streams, and the
  wavelet level count. Changing alphabets changes packing; it changes
  nothing about the algorithm.
- **Execution ranges** belong to the *host*. Rank-space work can be split into
  any number of execution ranges (recorded, when present, in an optional
  `exec_range_dir` member that carries only global bases/carries). Range
  size is a build-time resource choice: the logical index digest, all
  members, and all query answers are **range-size invariant** — pinned by
  tests at multiple range counts and by the digest construction, which
  excludes range metadata.

The same orthogonality covers worker counts and phase blocks: they are
execution-only and never appear in container identity or answers.

## 2. The build pipeline (token XSTK3 v3 path)

```
S1  front-end/tokenizer: bounded lanes; Tier-1 sidecar or bound built-in
     tokenizer; emits the content token stream + document table inputs
S2  recursive PFP parse/lift over the ID tape (pfp_parse ids / pfp_lift)
S3  S3-LAYERFLAT expansion (owned-offset prefix radix)
S4  streaming wavelet build (levels = alphabet levels) + inverse-decode verify
S5  XSTK3 pack (manifest, docs, C, wavelet, SA members)
S6  fail-closed validation
S7  post-pack scratch cleanup (success only: docs.spool, s4/wavelet.bin,
     s4/samples_s3.bin; journal/logs and unknown/user files untouched)
```

### 2.1 S2 — the PFP lift

One sequential parse of the immutable tape keeps dictionary phrases by
reference, deduplicates them, and assigns IDs in lexical order; the new tape
`P` is those integer IDs in original order. Suffixes of `P` (suffixes starting
at phrase boundaries — not one record per symbol of the corpus) are ranked at
the smaller level and induced back down; when a deeper level is warranted,
its input is again the previous ID tape (the parse of the parse — the level
is chosen once per corpus by a census measurement, never per-row). The
prefix-free-parse ordering guarantee — distinct eligible representatives
are prefix-free, so dictionary order is final group order, and within an
equal group the already-sorted next-parse suffixes decide — is what S3
consumes. No stage ever compares text symbols per occurrence to establish
order.

### 2.2 S3 — owned-offset prefix-radix expansion (current shape)

`expand_owned_offsets` refines the parse-owned offsets (the positions where
suffix order is still undecided) by MSD prefix radix into the complete suffix
permutation of `Q`, in external memory, layer by layer. The current shape
reflects the W14–W17 efficiency work:

- **One-stage radix digit per symbol.** One layer per symbol depth with
  `1 + sigma` buckets (bucket 0 = end-of-window; one full-width digit per
  symbol), replacing the earlier two-stage high/low split — half the layers,
  identical lexicographic result.
- **Fused phase A/B.** One route read per layer performs grouping and
  emission together; active child payloads use block-local dense group ids
  stitched after the layer into the exact global gid/rank/gap stream.
- **Predecessors ride the route.** Every route record bit-packs
  `prev_sym = Q[p-1]` (alphabet width), captured by the sequential,
  position-ascending sweep. Leaf emission never reads the tape in scattered
  position order.
- **Packed leaf spool, no permutation bitmap.** Spool symbols are packed
  continuously at the alphabet width; permutation completeness is proved
  structurally (strict route-position order, layer record accounting, strict
  leaf order, final rank-spool coverage of `[0, n)`) instead of an `n/8`
  bitmap touched at random.
- **Bounded occupancy machinery.** Parallel descriptor scans, one route file
  per phase block, bounded block fanout, weighted single-parent shards,
  direct p-block scatter (no per-bucket streams, no serial k-way heap merge),
  64 KiB shard buffers, 256 KiB payload frames, batched hole-punching,
  monotone occurrence cursors, precomputed successor sort keys, bounded
  inner sort pools, enforced leaf-window bounds.

### 2.3 Ordered records (GOR v1 rows, GOR v2 compact SXI2 spool)

The final rank-ordered merge hands records to an **`OrderedRecordSink`**
(schema `xsa-ordered-record-v1`): one logical record per suffix rank with
`p` (tape position), `pred` (BWT symbol), and — when the projection asks —
exact adjacent `lcp` and/or a prefix-delta column. The minimal projection
(`need_p = false, need_lcp = false, prefix_len = 0`) emits exactly the packed
BWT, SA samples, counts and BWT digest, byte-identical to the historical
emitter; its leaf-spool format is byte-identical as well. Richer projections
are what a byte/SXI2 serializer consumes (positions, LCP, and prefixes for
run/chi/trie members) without ever reading the tape at random in rank order.

The SXI2 ordered projection (`RecordProjection::SXI2`: `need_p = true,
need_lcp = true, prefix_len = 0`) uses the **GOR v2 compact leaf spool**:
positions are bit-packed continuously at `ceil(log2 n)` bits/row, LCP values
use canonical LEB128 varints with exact long-value escapes, row-sample and
prefix columns are omitted (SA samples derive from the exact per-row
positions), and rank-adjacent leaf runs coalesce into one descriptor whose
intra-spool boundary LCPs are materialized from the prior leaf tail and
structural hints. Logical `(p, lcp, pred)` rows and the
`GorStreamValidator` rank/permutation/LCP coverage checks are unchanged.

### 2.4 S4 — wavelet/FM core

The ordered BWT feeds a **streaming wavelet build**: one stable-partition
level per alphabet bit (`levels`), 512-bit rank blocks, over all `n` rows,
with an inverse decode verifying the member before acceptance. The global
members are the C table (`sigma+1` cumulative counts; virtual END frequency
exactly 1), the wavelet, and SA samples (every 64th row's position for
LF-walk reconstruction). Once the container is packed, open-validated and
published, S7 removes the retained `docs.spool`, `s4/wavelet.bin` and
`s4/samples_s3.bin` scratch files; failure paths leave scratch for inspection
and no journal/log or unknown/user file is removed.

## 3. Artifact adapters

### 3.1 Token — XSTK3 v3

The stored tape is **content tokens plus one virtual END** — no separator or
terminator symbols are inserted (`N = token_count + 1`). Public vocabulary is
frozen: content `0..=100277`, virtual SEP `100278` (a query-time branch at
document ends, never stored), TERM retired. The `DocumentTable` tiles content
ordinals; empty documents and the all-empty corpus are valid edges. Exact
answers validate candidate rows against the DocumentTable (NO-CROSS
exclusion; document-end rows classified as virtual SEP) and report honest
candidate-row cost. Full format and query contracts: [FORMATS.md](FORMATS.md)
§1. The token build's post-pack cleanup is limited to its known generated
S4/docs scratch files; it never changes container bytes or the logical digest.

### 3.2 Byte — SXI2 v10 (product path today)

The shipped byte container is still built by the range-native byte stack:
PFP byte parse → lexicographic PFP ranges → bounded fragments (runs/anchors/
directories and exact chi carry) → ordered 12-byte row records (position,
adjacent LCP, predecessor byte) with a 9-byte prefix sideband → the finish
writer → SXI2 v10 members (block-compressed runs, chi witness set, locate
anchors, run/per-symbol directories, document starts, boundary-aware context
trie, optional names). The chi sweep is an exact 256-column threshold machine
over the ordered run stream — never reconstructed from summaries. SXI2 v10
is forward-only: one reader, anything else refused by name. Format summary:
[FORMATS.md](FORMATS.md) §2.

## 4. Query interfaces

- **Byte (`sxi2`):** `query` (count/locate), `mem` (maximal exact matches,
  batch/serve), `branches`, `read`/`project`/`bridge`/`matches` (document-
  scoped, boundary-clamped answers; the container stores no text, so
  byte-printing commands require `--corpus`), `sample-rows`, `seeds`,
  `fanout`, `stats`/`sxi-info`, `lcp-verify` (the correctness gate).
- **Token (`xstk3`):** `token-view` (next-token, count, branch, byte-span
  query), `consult` batch extraction (bounded-memory, resumable windows) and
  the `XTQC1` online session (pointers with mandatory depth; extend/branch/
  summary/ladder/count/scoped operations). Depth is semantically mandatory
  in every pointer operation because document-boundary classification
  depends on it.

## 5. Unification status (and the disk blocker)

The byte product path does not yet run on the generic S3 core, but the
unification is designed, prototyped and integrated behind the sink interface:

- **GOR v1/v2 sink** with optional `pos`/`lcp`/`prefix` spool columns (exact
  structural and boundary LCP); GOR v2 adds the compact SXI2 ordered spool
  (bit-packed positions, canonical LEB128 LCP, coalesced descriptors, omitted
  row-sample/prefix columns); minimal XSTK3 projection byte-identical.
- **No-copy byte Q source** (`QSource::Raw`): the raw corpus file *is* the
  tape through a 512-byte code map and a bounded block cache — no second
  on-disk copy of the text. Disk-backed `ByteVirtualEnd` tape/DocumentTable
  and `pfp_parse ids-raw` parity landed with it.
- **Full-pipeline byte oracle:** a 1,000,003-symbol fixture runs the complete
  generic chain (PFP + S3-LAYERFLAT + S4) and matches an independent suffix
  oracle on every row, BWT, C, wavelet, SA sample and predecessor; document
  partitions do not change suffix order.

**No byte product switch has been made.** The recorded blocker is disk: the
GOR v2 compact SXI2 ordered spool projects to **~0.68 TB at 100 GB**
(bit-packed positions + canonical varint LCP + byte symbols + coalesced
descriptors; down from ~1.1 TB for the fixed-width GOR v1 spool) and
**~9.5 TB at Pile scale**, still above the ~3.5 TB Pile disk target. GOR v2
is therefore **not Pile-fit**; streaming SXI2 fragments remain the next stage
before the byte product path moves onto the generic machine. The token path
is unaffected (17/8 bits per spool row; ~3.80 TB peak scratch ledger at the
1 TB reference, with a physical 110% free-space check).

## 6. Invariants every change is held to

- **ONE MODE:** every phase's resident set is the workspace dial plus O(1)
  buffers at every scale; no phase holds a corpus- or dictionary-proportional
  structure in RAM. Verified by byte-identical outputs across dial settings.
- **NO STORED BYTES:** the corpus is the only copy of the text; every file
  the machine writes is positions, IDs and references (the per-level type
  table is the one permitted exception).
- **NO-CROSS:** document starts clamp context/query only; they never enter
  suffix order.
- **Sequential-access law:** structures are touched in storage order or pay
  random-page costs that make phases infeasible at scale
  ([MACHINE_LAW.md](MACHINE_LAW.md)).
- **Fail-closed, by name:** every format, numeric, integrity or budget
  violation refuses with a named code; no partial or sampled public answer.
- **Execution boundaries are invisible:** worker counts, phase blocks and
  execution ranges never change logical identity, digests or answers.
