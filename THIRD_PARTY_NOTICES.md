# Third-party notices

License audit of the vendored dependency closure, as shipped in the crate at
the extraction commit. The project license is MIT ([LICENSE](LICENSE)).

**What is built into the product:** the `xsa` binary compiles its native
stages (`pfp_parse`, `typed_tape`, `pfp_lift`, `stream_rank`, `pfp_rows`,
`xsa_finish`, `scatter_sort`, `cross_lcp_merge`, `chunk_frontend`,
`check_pieces`) **from first-party sources shipped in the crate**
(`runtime`), plus the Rust dependencies below. The vendored *upstream*
native sources (PFP++, rpfbwt, the AGC closure, and the other C/C++ projects
listed in §3) are retained in the crate as the offline build input; **no
product stage is built from them today**. License files for every archived
dependency are included inside the source archives.

## 1. First-party crates

| crate | license |
|---|---|
| `xsa` | MIT |
| `agc2flat` (path dependency inside the package) | MIT |
| `ragc-core`, `ragc-common` (pinned `ekg/ragc`, rev `40e5cad1…`) | MIT (as declared in the crate manifests; the vendored copies carry no separate license file) — vendored as source in `vendor/ragc-core`, `vendor/ragc-common`, extracted from the AGC closure below |

## 2. Rust dependencies (registry-resolved)

Direct `xsa` dependencies: `anyhow`, `libc`, `rayon`, `flate2`, `memmap2`,
`serde_json`, `tiny_http`, `tempfile`, `sha2`, and the pinned official
`tokenizers =0.22.2` (Apache-2.0; fixed feature set: `onig` regex backend,
no progressbar/esaxx). The `onig`/`onig_sys` crates build the bundled
**Oniguruma** C library (BSD-2-Clause). All other registry crates in the
`Cargo.lock` closure (the standard Rust ecosystem: crossbeam, serde, hashbrown,
zstd-safe/zstd-sys link wrappers, etc.) are MIT OR Apache-2.0 dual-licensed
unless their crate file states otherwise; each crate's license files ship in
the vendored source archives.

Vendored AGC-adapter Rust closure (`vendor/agc-cargo.tar.xz`, identities in
`rust-linux-packages.json`; the pinned `ragc-core`/`ragc-common` sources are
extracted from it into `vendor/ragc-core`/`vendor/ragc-common`): the `ragc`
crates plus their registry
closure (adler2, ahash, bincode, clap, crossbeam family, dashmap, serde
family, tikv-jemallocator/tikv-jemalloc-sys, zstd family, and others), each
with its license files in the archive. Notable non-dual licenses in this
closure: **jemalloc** (BSD-2-Clause, via tikv-jemalloc-sys) and the **zstd**
C library (dual BSD-3-Clause OR GPL-2.0; the BSD-3-Clause option applies to
library use).

## 3. Vendored native sources (`vendor/native.tar.xz`)

Pinned upstream identities (URLs and commits/submodules) are recorded in
`vendor/native-provenance.json`. Licenses below were read from the
license files carried in the archive.

| project | upstream | license (as vendored) |
|---|---|---|
| PFP++ (`pfp`) | marco-oliva/pfp @ `1a5f114a` | **GPL-3.0** |
| rpfbwt | marco-oliva/r-pfbwt @ `1fea5c30` | MIT |
| AGC | refresh-bio/agc @ `e67e3fc8` | MIT |
| — isa-l | agc/3rd_party @ `7e39a2ba` | BSD-3-Clause |
| — libdeflate | agc/3rd_party @ `c3330b46` | MIT |
| — mimalloc | agc/3rd_party @ `4e50d671` | MIT |
| — pybind11 | agc/3rd_party @ `0ed20f26` | BSD-3-Clause |
| — raduls-inplace | agc/3rd_party @ `e92985bf` | BSD-2-Clause |
| — zlib-ng | agc/3rd_party @ `6a4471cd` | zlib |
| — zstd | agc/3rd_party @ `3d1332fe` | BSD-3-Clause OR GPL-2.0 |
| TeraTools | ucfcbb/TeraTools @ `08e7fccc` | MIT |
| CLI11 | CLIUtils/CLI11 @ `dd0d8e4f` | BSD-3-Clause |
| libdivsufsort | simongog/libdivsufsort @ `82b01f76` | MIT |
| gsacak (gsa-is) | felipelouza/gsa-is @ `1e533019` | MIT |
| kseq (from seqtk) | lh3/seqtk @ `fe1cc9e8` | MIT |
| malloc_count | bingmann/malloc_count @ `fafc43cc` | MIT (per vendored README) |
| mio | mandreyel/mio @ `8b6b7d87` | MIT |
| pfp_ds | marco-oliva/PFP-DS @ `60ba1fa5` | MIT |
| rle_string | marco-oliva/rle_string @ `56d4520e` | MIT |
| sdsl-lite | simongog/sdsl-lite @ `c32874cb` | **GPL-3.0-or-later** |
| — googletest (sdsl/external) | `c2d90bdd` | BSD-3-Clause |
| — libdivsufsort (sdsl/external) | `0f24acd8` | MIT |
| spdlog (bundles fmt) | gabime/spdlog @ `76fb40d9` | MIT |
| hayai | nickbruun/hayai @ `dbc97e90` | MIT-style ("as-is") |
| smhasher | aappleby/smhasher @ `07bb4de1` | **no dedicated license file in the vendored tree (gap — resolve before any redistribution of that subtree)** |
| zstr | mateidavid/zstr @ `7a94c2a4` | MIT |
| htslib | samtools/htslib @ `9431a6a0` | MIT |
| — htscodecs | `b9fc194f` | MIT |

**Distribution note:** because PFP++ (GPL-3.0) and sdsl-lite
(GPL-3.0-or-later) are vendored *source* inputs that are not compiled into
the shipped product stages, the MIT project license governs the distributed
binaries as built today; any future product stage that begins linking one of
the GPL-family vendored sources must revisit this notice and the licensing of
the resulting binary. The `smhasher` license gap above is recorded rather
than silently resolved.

## 4. Where to verify

- `vendor/native-provenance.json` — pinned upstream URLs/commits.
- `vendor/native.tar.xz`, `vendor/agc-cargo.tar.xz` — the vendored
  sources, each dependency with its license file(s).
- `vendor/pruned-paths.json` — every path omitted from the archives
  (unused test fixtures, old binding copies, unbuilt payloads).
- `vendor/rust-linux-packages.json` — the compiled Rust closure of the
  AGC adapter.
- `cargo build` prints a `BUILD_BUNDLE stages=... qualifiers=...` line naming
  exactly which stages were compiled into the binary.
