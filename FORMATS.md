# XSA on-disk formats (current version)

Two containers exist, dispatched **by magic, not by suffix**: byte **SXI2 v10**
(`<name>.sxi2`) and token **XSTK3 v3** (`<name>.xstk3`). Both are
forward-only: each reader refuses anything else by name with the rebuild
instruction — including the superseded token XSTK2 (`TOKEN_INDEX_SUPERSEDED_XSTK2_REFUSED`),
the sharded XSTK1 (`TOKEN_INDEX_SHARDED_XSTK1_REFUSED`), and, from the byte
reader's side, any non-SXI2 magic (`TOKEN_INDEX_FORMAT_REFUSED`; mutual refusal).

All integers little-endian; SHA-256 identity hashing; atomic
`.partial`-then-publish with no overwrite; resumable, journaled scratch with
corrupt-scratch rebuild and foreign-plan refusal.

---

## 1. XSTK3 v3 — token-space index

### 1.1 Vocabulary and internal mapping

| concept | value | rule |
|---|---:|---|
| content tokens (public) | `0..=100277` | `vocab_size = 100278`, frozen |
| virtual SEP (public branch) | `100278` | synthesized at query time at document ends; **never stored** |
| TERM (public) | `100279` | **retired**: never stored, accepted, or emitted |
| public token-space marker | `100280` | frozen row-header/HELLO schema marker |
| internal END code | `0` | occurs exactly once, at `S[N-1]` |
| internal content mapping | `t -> t + 1` | internal content range `1..=100278` |
| internal sigma | `100279` | codes `0..=100278` |
| word bits / wavelet levels | `17` / `17` | rank block bits `512`, SA stride `64` |

Note the deliberate near-collision: internal code `100278` is **public content
token `100277`**, while public virtual SEP is `100278`. They are distinct
public keys and may both appear in one answer.

### 1.2 Stored sequence and orientation

```
T_codes = [t + 1 for t in content tokens]     (length T = token_count)
S       = T_codes ++ [END]                    (length N = T + 1)
Q       = rotate_left(reverse(S), 1) = reverse(T_codes) ++ [END]
```

No SEP or TERM symbols are stored; there are no separator/terminator counters
(`virtual_end_count = 1`; stored separator/terminator counts derive to zero).
The adapter presents `S`; the engine's fixed rule produces `Q`. Backward FM
search over `Q` selects rows whose BWT predecessor is the **forward next
token** after the context — the next-token histogram semantics. The byte
adapter's opposite orientation (§2) is a separate adapter fact, not a flag.

### 1.3 DocumentTable (`docs` member, required)

Content-token ordinals in `[0, T)`, one 16-byte row per document in document
order: `token_first_global` (u64, `start_0 = 0`), `token_count` (u32),
`flags` (u32; bit0 = empty, no other bits).

Invariants: rows tile `[0, T)` contiguously with no gaps; `end_{D-1} = T`;
counts sum to `T`; empty documents are valid anywhere, and the all-empty
corpus (`T = 0, N = 1`) is a valid build; `doc_count = 0` is refused
(`TOKEN_INDEX_GLOBAL_TABLE_INVALID`). `locate(pos)` returns the owning
document and distance to its end; `pos = T` (virtual END) locates nothing.
The legacy virtual-start relation (`start_d + d`) is **derived** for
batch-coordinate compatibility, never stored — there is no `token_starts`
member (member id 3 and the `XSTT2` magic are refused by name:
`TOKEN_INDEX_TOKEN_STARTS_FORBIDDEN`).

### 1.4 Query semantics (NO-CROSS validation, virtual SEP)

For a content pattern `P` of depth `d >= 1`:

1. Map tokens to internal codes `c = t + 1`; SEP/TERM in `P` refuse
   (`INVALID_PATTERN` / consult equivalents).
2. Backward FM search over `Q` yields the candidate interval `[lo, hi)`.
3. Every candidate row that contributes to an exact answer is
   **located and validated** against the DocumentTable (SA-sample + LF walk,
   bounded by stride 64, plus a document lookup): a row is a valid occurrence
   only if `[p, p+d)` lies wholly inside one document.
   - cross-document pseudo-rows are excluded from every public answer;
   - a valid row with `p + d == end_d` contributes the **virtual SEP `100278`**
     branch (`end_is_doc_end = true`);
   - a valid row with `p + d < end_d` contributes the next content token;
   - internal END `0` and TERM `100279` are never public.
4. Zero-depth/root pointers and empty contexts are **empty** (`OFF_CORPUS`,
   zero counts) — never global corpus totals.

**Cost honesty.** Exact answers require candidate-row validation, so cost is
proportional to candidate rows `hi - lo` (which can exceed semantic support
because of pseudo-rows). `--exact-budget` is checked against candidate work
and refuses `EXACT_BUDGET_EXCEEDED` past it; `--doc-restrict-cap` /
`--boundary-cap` apply to candidate rows before validation
(`CONSULT_TOKEN_DOC_SCOPE_REFUSED` past cap). No silent sampling anywhere;
inconsistent state fails closed (`TOKEN_INDEX_QUERY_INCONSISTENT`).

**Operations** (`token-view --op …`, batch `--windows`, consult `XTQC1`):
`next-token` (exact validated histogram incl. virtual SEP), `count` (one
public symbol; content or SEP), `branch`, `--summary` v6 rows (entropy,
top1/top2, singleton, Simpson, sum-of-squares, boundary fraction, top-k
`<= 64` in `(-count, symbol asc)` order), `ladder` (depths `1..=1024`),
scoped summary (`exclude_source`, `doc_restrict`, `exclude_doc_source`
flags), batch windows (rolling `<= 1024` context, SEP sentinel resets
context, per-row flags, `off`/`depth` coordinates), and `--op query` byte
spans (bound direct tokenizer, sidecar-free by default; optional read-only
Tier-1 sidecar; missing span source refuses
`TOKEN_INDEX_SPAN_SOURCE_REQUIRED` — no silent re-tokenization). Online
pointers are 32 B (`XTP1 | u32 depth | u64 lo | u64 hi | u64 index_tag`);
**depth is mandatory** for every pointer operation (boundary classification
depends on it); `EXTEND` maps content `t -> t+1` and increments depth;
cross-index pointers are refused by tag.

**Answer parity.** Every semantic answer equals the superseded XSTK2 answer
on the same content/doc table (status, supports, histograms, summaries,
ladders, scoped/batch/consult fields, locate fields). Index coordinates
(`lo`/`hi`, `row`) and costs are XSTK3's own and range-size invariant.

### 1.5 Container layout

```
offset 0    fixed header, 560 B (zero-padded)
payload     members, 8-byte aligned, ascending member id:
              1  manifest (canonical JSON, required)
              2  docs DocumentTable (required)
              4  exec_range_dir (optional; execution-only ranges)
              5  span_binding (optional; exactly 248 B)
             32  global_c_table      (magic XGTC3)
             33  global_wavelet       (magic XGWV3)
             34  global_sa_samples    (magic XGSA3)
member dir  member_count x 72 B entries, sorted by member_id
footer      72 B: magic copy, directory offset/bytes, member count,
            payload checksum, file bytes
```

Header constants (any mismatch refuses): magic `XSTK3\0\0\0`, version `3`,
flags `0`, `header_bytes 560`, `member_entry_bytes 72`,
`public_token_space 100280`, `vocab_size 100278`, content min/max `0`/`100277`,
`public_sep_id 100278`, internal end/bias/sigma/content-max
`0`/`1`/`100279`/`100278`, `wavelet_levels 17`, `rank_block_bits 512`,
`sa_stride 64`, `orientation_id 3` (`token_reversed_virtual_end_cyclic_bwt`),
`hash_id 1` (SHA-256), `boundary_policy_id 1`
(`token_virtual_end_document_table_v1`), `global_suffix_codec_id 1`,
`doc_count D >= 1`, `token_count T`, `symbol_count N = T+1`,
`virtual_end_count 1`, an 11-slot SHA-256 identity block (tier-1 manifest,
tokenizer, container, raw, m15, seps, meta, token-id stream, per-doc token
counts, docs member, logical index), and `word_bits 17`.

Global members: **C table** — `sigma+1` u64 cumulative counts with END
frequency 1 and content sum `N-1` (exact BWT histogram agreement);
**wavelet** — 17 levels of stable partitions, LSB-first packed bitvectors,
`ceil(N/512)` cumulative-rank blocks per level; **SA samples** —
`ceil(N/64)` u64 values `SA_R[64k] in [0,N)`. Execution ranges, when present,
tile `[0, N)` and carry only global bases/carries; they are excluded from
logical identity, and all answers are range-size invariant.

`logical_index_sha256` is a fixed-order SHA-256 over the logical members and
schema constants (excluding manifest, exec ranges, span binding, input mode
and offsets), so it is invariant to execution range size and span-binding
presence.

### 1.6 Named refusals (selection)

Container/open: `TOKEN_INDEX_SUPERSEDED_XSTK2_REFUSED`,
`TOKEN_INDEX_SHARDED_XSTK1_REFUSED`, `TOKEN_INDEX_VERSION_UNSUPPORTED`,
`TOKEN_INDEX_HEADER_MISMATCH`, `TOKEN_INDEX_FOOTER_MISMATCH`,
`TOKEN_INDEX_MEMBER_SHA_MISMATCH`, `TOKEN_INDEX_TRUNCATED`,
`TOKEN_INDEX_TOKEN_STARTS_FORBIDDEN`, `TOKEN_INDEX_UNSUPPORTED_MEMBER`,
`TOKEN_INDEX_GLOBAL_TABLE_INVALID`, `TOKEN_INDEX_C_TABLE_MISMATCH`,
`TOKEN_INDEX_WAVELET_INVALID`, `TOKEN_INDEX_SA_SAMPLE_OUT_OF_RANGE`,
`TOKEN_INDEX_RANGE_DIR_INVALID`, `TOKEN_INDEX_MANIFEST_MISMATCH`,
`TOKEN_INDEX_IDENTITY_MISMATCH`, `TOKEN_INDEX_LOGICAL_DIGEST_MISMATCH`,
`TOKEN_INDEX_TERM_RETIRED_REFUSED`, `TOKEN_INDEX_SEP_POLICY_INVALID`.

Query/dispatch: `INVALID_PATTERN`, `EXACT_BUDGET_EXCEEDED`,
`TOKEN_VIEW_SOURCE_REQUIRED`, `TOKEN_VIEW_SOURCE_CONFLICT` (exactly one of
`--token-index` xor `--container`),
`TOKEN_INDEX_SPAN_SOURCE_REQUIRED`, `TOKEN_INDEX_QUERY_INCONSISTENT`, and the
consult family (`CONSULT_TOKEN_DEPTH_REFUSED`,
`CONSULT_TOKEN_SUMMARY_TOPK_REFUSED`, `CONSULT_TOKEN_LADDER_DEPTHS_REFUSED`,
`CONSULT_TOKEN_COUNT_SYMBOL_REFUSED`, `CONSULT_TOKEN_SCOPE_FLAGS_REFUSED`,
`CONSULT_TOKEN_DOC_SCOPE_REQUIRED`, `CONSULT_TOKEN_DOC_SCOPE_REFUSED`,
`CONSULT_TOKEN_PROTOCOL_PTR_INDEX_MISMATCH`, `CONSULT_TOKEN_INVALID_PATTERN`,
malformed-frame `..._BAD_*`). Resource admission:
`TOKEN_INDEX_FREE_SPACE_REFUSED`, `TOKEN_INDEX_CAP_PROFILE_RETIRED`.

---

## 2. SXI2 v10 — byte container (summary)

One readable byte shape, produced by `xsa build`; the query kernel opens
members lazily with a fixed decoded-block cache and never materializes a
per-run column.

- **Envelope:** 64 B header — magic `SXI2`, version `10`, `n` (= corpus bytes
  + 1, including the one virtual END row), `k = 1`, `r` (BWT runs),
  member count, header+directory bytes, file length, flags, CRC32 — and a
  trailing directory of 40 B entries `{id, codec, offset, bytes, count,
  checksum, reserved}` sorted by id, members 8-byte aligned.
- **Order:** canonical forward byte suffix order of `T ++ [END]` with the
  virtual END row first (END sorts below every raw byte). Row `p = 0` alone
  carries the virtual-END predecessor; every other row's predecessor byte is
  `T[p-1]`. Document boundaries (m15) are metadata: they never split suffixes,
  clip LCPs, or enter suffix order.
- **Members** (product set): `m1` block-compressed run stream (canonical
  Huffman heads + gamma run lengths in 1024-run blocks, trailing block
  directory; the C table), `m5` χ witness set (Elias–Fano; exact from the
  ordered run stream, never from summaries), `m11` locate anchors (tail
  position of every `2^exponent`-th run; default stride 64), `m12`/`m13` run
  and per-symbol run directories (two-level bisects), `m15` document starts
  (sampled absolute anchors + LEB128 gaps, stride 64), `m20` the
  boundary-aware context trie (depth 8 contexts, 9-bit edges `0 = END`,
  `1 + byte`, NO-CROSS clamped, optional exact document ids), `m4`/`m7`
  record anchors/byte permutation, and optional `m16` document names.
  `m14` (LCP over runs) is opt-in and absent from the pinned v10 products.
- **Query contract:** `--count` answers from rank steps; locate uses m11
  anchors + LF walk; document-restricted query uses m15. The container has no
  alphabet and one orientation — `--mode` is refused. The container stores no
  text: byte-printing commands require `--corpus FILE` and refuse without it.

---

## 3. Acceptance pins (absolute, current)

**Byte SXI2 v10 pins — absolute acceptance gates; they must not change:**

| corpus | SHA-256 | bytes |
|---|---|---:|
| 100 MB | `ee8d83b1d41a9cca4609f02c36e4af02cfefac0f7d1449610270011be8570a9c` | 91,598,584 |
| 1 GB | `5aa10baceb00b657af078683d5f151b386b7fb4c469c92c7871913117192ee8b` | 846,903,896 |
| 10 GB | `5f133df37dd24cea64d410a66320b8c60831b1d565edf1df78e779e9eedaf9c7` | — |
| 100 GB | `312958d1f52a479394773f4142dfc74405d3dd5a3d6620b7d706a5b18a27d542` | 69,146,841,904 |

plus the byte virtual-END lab/all-N oracle tests and SXI2 reader/byte-consult
outputs.

**Token XSTK3 v3 pins (current binary, exact through the W14–W17 work):**

| corpus | output bytes | logical digest |
|---|---:|---|
| A3 fixture | — | `48ae06cb…` (`48ae06cbe8a5886e28e50bc0876d741012e691c593c0ed499cfc977890e3399b`) |
| 100 MB | 62,090,824 | `06529f021f3ae45954a2172c463c51d1a8119a9b52fa0c66ae3d9170021c82e6` |
| 1 GB | 616,934,176 | `19674e31ef9744c80ebcffaea3e043d522f1a519e0125f6b6e0c075d08c3f0a2` |
| 10 GB | 6,200,800,816 | `2238fa53ad6296dc20c76985a9a5116ced7c92dc89c1d28d5dc1a2f65a43bd21` |

The superseded XSTK2 token pins are retired as acceptance pins (historical
read-only evidence); the content-derived identity hashes
(`token_id_stream_sha256`, `token_counts_sha256`) are the semantic-parity
bridge across the format change. Historical receipts are never edited.

**Resource/ledger invariant:** the 1 TB reference S3 scratch ledger is
3,801,851,229,434 B with required free 4,866,049,941,799 B (110% margin);
see [PERFORMANCE.md](PERFORMANCE.md).
