# XSA — suffix-array construction over alphabets of any type

XSA is a general-purpose system for building suffix-array-family indexes over
**alphabets of any type** — raw bytes, tokenizer vocabularies, or arbitrary
integer alphabets. One engine, the prefix-free-parse (PFP) recursive lift,
produces exact suffix order, BWT, SA samples and FM/wavelet structures under
bounded memory; thin artifact adapters and query interfaces sit at the ends:

```
generic front-ends (byte reader, tokenizer, integer tape)
        |
        v
SymbolTape + DocumentTable          one tape of integer symbols + document ranges
        |                            (boundaries are metadata; they never enter order)
        v
shared PFP recursive parse/lift     parse -> dictionary IDs in lexical order ->
        |                            sort suffixes of the ID tape -> induce back down
        v
S3-LAYERFLAT owned-offset           MSD prefix-radix refinement of parse-owned
prefix-radix expansion              offsets into the full suffix permutation
        |
        v
ordered suffix/BWT/SA records       one rank-ordered record stream
        |                            (positions, predecessors, optional LCP/prefix)
        +--> byte adapter  -> SXI2 v10   block-compressed runs, chi, anchors, trie
        +--> token adapter -> XSTK3 v3   global BWT/FM/wavelet/C/SA + DocumentTable
        v
query interfaces                    count/locate/mem/context/next-token/serve
```

Two design rules hold the whole system together:

- **The one-path principle.** There is one engine. No runtime orientation
  flag, no alphabet threshold, no codec chooser, no scale switch, no second
  ordering algorithm. A front-end *declares* the order in which it presents
  its tape (`S`); the engine always expands suffixes of
  `Q = rotate_left(reverse(S), 1)`. Byte and token front-ends may present
  opposite orientations through the same code because orientation is a
  declared adapter fact, not a machine mode.
- **Word-width/range orthogonality.** The symbol width (`word_bits` — 8 for
  the byte alphabet, 17 for the 100,278-symbol token alphabet, any width for
  a custom alphabet) is a property of the alphabet and only affects packing.
  Execution ranges (rank-space work partitions) are a property of the machine
  running the build. The two are orthogonal: outputs, digests and answers are
  byte-identical across worker counts, phase blocks and range sizes, and
  execution boundaries never enter container identity.

The container stores **no text**: every file the machine writes is positions,
IDs and references. Counting and matching need nothing else; commands that
print bytes take `--corpus FILE` and refuse by name without it. Every
operation reports its wall/CPU cost; every refusal is by name, with the
numbers that caused it — no silent sampling, no degraded mode, no hidden
environment gate.

## Current artifacts

| artifact | format | contents |
|---|---|---|
| `<name>.sxi2` | **SXI2 v10** (byte) | block-compressed BWT run stream, run/locate anchors, chi witness set, document starts, document names (if present), boundary-aware context trie; one reader, forward-only |
| `<name>.xstk3` | **XSTK3 v3** (token) | one global BWT/wavelet/C/SA core over a virtual-END token tape + `DocumentTable`; exact next-token histograms, counts, summaries, ladders, scoped and online pointer queries |

Formats and acceptance pins: [FORMATS.md](FORMATS.md).

## Quick build and install

Native **Linux x86_64** host with a Rust toolchain, a C++20 toolchain
(GCC/G++ with OpenMP), CMake, Make, patch, the zlib/OpenSSL development
libraries, and Python >= 3.12 (needed to compile in a checkout, not to run).
Cross builds, non-Linux hosts and non-x86_64 targets are rejected explicitly.

```sh
cargo install --git https://github.com/spinozans/xsa xsa --locked  # from GitHub
cargo install --path . --offline --locked       # from a checkout
xsa --version                                    # build, source and bundle identity
```

The `--git` form must name the `xsa` package: the repository workspace
carries a second binary, `agc2flat`, so cargo refuses to pick a package by
itself. The crate is not published on crates.io, and `cargo package`/`publish`
cannot carry its private dependencies under cargo's packaging model (see
[BUILDING.md](BUILDING.md)). The supported source distribution is a clone of
this repository or its `git archive` source tarball — both fully
self-contained and offline-buildable: the `agc2flat` path dependency and the
pinned `ragc` sources ship inside the repository. Full prerequisites,
vendoring, bundle identity and test/qualification instructions are in
[BUILDING.md](BUILDING.md).

## Command surface (overview)

```sh
# byte index (SXI2 v10)
xsa build novel.txt --docs-map map/ -o index.sxi2 -v    # or --input FILE|DIR, --dataset DIR, --agc
xsa query   index.sxi2 "the "                # counts straight from mmap
xsa mem     index.sxi2 "the quick brown fox" # maximal exact matches
xsa read    index.sxi2 --node <token> --corpus c.bin
xsa matches index.sxi2 --doc 42 --corpus c.bin
xsa stats   --sxi index.sxi2                 # header, members, chi/r law check
xsa lcp-verify index.sxi2 --corpus c.bin     # the correctness gate

# token index (XSTK3 v3)
xsa token-build --input-mode tier1-sidecar --tokenizer-sidecar MANIFEST -o tok.xstk3
xsa token-view --token-index tok.xstk3 --patterns pats.txt --op next-token
xsa consult --container tok.xstk3 --serve    # persistent XTQC1 token online session
```

| area | commands |
|---|---|
| build (byte) | `build` (raw+map, `--input FILE\|DIR`, `--dataset`, `--agc`), `corpus --wikipedia/--pile-map/--pile-verify` |
| build (token) | `token-build` (Tier-1 sidecar or bound built-in tokenizer) |
| query | `query`, `mem`, `branches`, `read`, `project`, `bridge`, `matches`, `sample-rows`, `places` |
| token query | `token-view` (`next-token`, `count`, `query`, `branch`), `consult` (batch windows and `--serve` XTQC1 pointers) |
| sampling/scoring | `trie-member sample` (uniform, reproducible), `seeds`, `fanout`, `stateless-bench` |
| verification | `lcp-verify`, `lcp --audit`, `docstarts verify`, `stats`, `sxi-info` |
| identity | `version`, `install --versioned`, `readme`, `algorithm` (docs embedded from the built tree) |

Serve modes (`mem --serve`, `seeds --serve`, `branches --serve`, `consult`)
open the index once and answer framed streaming requests on stdin/stdout. Run
`xsa` with no arguments for the full, exact usage text.

## Measured status

Current-binary measured builds (see [PERFORMANCE.md](PERFORMANCE.md) for the
full ladder, resource policy and caveats):

| scale | token XSTK3 build | exact logical pin checked |
|---|---:|---|
| 100 MB | 15.81 s | `06529f02…` |
| 1 GB | 90.24 s | `19674e31…` |
| 10 GB | 1,221.2 s | `2238fa53…` |
| 100 GB | 16,182 s | `8d2860f4…` (pre-W22 validation completed at the extraction) |

The 1 GB and 10 GB pin checks ran to completion **before and independently
of** the 100 GB validation, which has now completed: exact logical pin
`8d2860f4…`, wall 16,182 s. The byte SXI2 product has byte-exact pinned
containers at 100 MB / 1 GB / 10 GB / 100 GB.

## Documentation set

| file | contents |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | the one symbol-tape/PFP/S3-LAYERFLAT machine, adapters, unification status |
| [BUILDING.md](BUILDING.md) | prerequisites, cargo build/test/package, bundled native stages, vendoring, qualification |
| [FORMATS.md](FORMATS.md) | SXI2 v10 and XSTK3 v3 on-disk formats, query contracts, acceptance pins |
| [PERFORMANCE.md](PERFORMANCE.md) | measured 100 MB–100 GB ladder, resource policy, 1 TB open items |
| [TAPE_VISION.md](TAPE_VISION.md) | the operator-approved algorithm the build implements (embedded as `xsa algorithm`) |
| [MACHINE_LAW.md](MACHINE_LAW.md) | the sequential-access law and its evidence |
| [PROVENANCE.md](PROVENANCE.md) | source repository, extraction commit, extraction note |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | vendored dependency licenses |
| [LICENSE](LICENSE) | MIT (as at the extraction commit) |
