# Building XSA

## Supported build host (only one)

- Native **Linux x86_64**. Cross builds, non-Linux hosts and non-x86_64
  targets are **rejected explicitly**.
- **Rust** toolchain (stable; `--locked` builds use the committed
  `Cargo.lock`).
- **C++20 GCC/G++ with OpenMP**, plus **CMake**, **Make**, **patch**, and the
  **zlib / OpenSSL development libraries** used by PFP/htslib.
- **Python >= 3.12** — needed to compile the crate in a checkout and to run the
  test/qualification scripts. No interpreter is executed while building or
  querying: the `xsa` binary orchestrates every stage itself.
- `BUILD_JOBS` limits native compilation parallelism (capped at four).
- Runtime requirements are just the standard native libraries (`libstdc++`,
  `libgomp`, zlib, OpenSSL on the tested host).

## Build

From a checkout:

```sh
cargo build --release --locked
```

or install a self-contained `xsa` executable:

```sh
cargo install --path . --offline --locked       # from a checkout
cargo install --git https://github.com/spinozans/xsa xsa --locked  # from GitHub
```

`--offline` needs a populated Cargo cache; otherwise normal registry
resolution is used. The crate is **not published on crates.io**. The
`--git` form names the `xsa` package because the repository workspace
carries a second binary, `agc2flat`; with two binary packages cargo
refuses to pick one by itself.

**`cargo package`/`cargo publish` cannot carry this crate.** Cargo's
packaging model rewrites every path or git dependency to a registry
requirement (even a path inside the package, declared as a workspace member
with a `version`), and it silently excludes nested package directories from
the tarball — so the private `agc2flat`/`ragc` sources can never ride inside
a `.crate`. This is the same limitation the source repository recorded when
it deferred the inlining decision, unchanged by the extraction. The supported
source distribution paths are:

```sh
git clone <this repository>                                  # a checkout clone
git archive --format=tar.gz -o xsa-src.tar.gz main           # self-contained source tarball
```

Both are fully self-contained and offline-buildable: the `agc2flat`
dependency is a path inside the repository, and the pinned `ragc` sources
are vendored under `vendor/ragc-core` and `vendor/ragc-common`, so a build
from a clone or from the tarball needs nothing outside it besides the
normal Cargo registry cache for the public dependencies.

## Bundled native stages and vendoring

The build compiles bundled native stages **from the sources shipped in the
crate** — `pfp_parse`, `typed_tape`, `pfp_lift`, `stream_rank`, `pfp_rows`,
`xsa_finish`, `scatter_sort`, `cross_lcp_merge`, `chunk_frontend`,
`check_pieces` — and prints one `BUILD_BUNDLE stages=... qualifiers=...` line
naming exactly what it bundled. **No upstream repository is fetched during a
build.**

- Vendored upstream identities (git URLs and pinned commits/submodules) are
  recorded in `vendor/native-provenance.json`: PFP++, rpfbwt, the AGC
  library (with isa-l, libdeflate, mimalloc, pybind11, raduls-inplace,
  zlib-ng, zstd), TeraTools, CLI11, libdivsufsort, gsacak, kseq,
  malloc_count, mio, pfp_ds, rlestring, sdsl-lite (with googletest and its
  libdivsufsort), spdlog, hayai, smhasher, zstr, and htslib (with htscodecs).
  These vendored sources are the offline build input; they are not all built
  into today's stages.
- The AGC adapter's Rust dependency closure (including pinned `ragc`) is
  vendored under `vendor/` with a source-replacement config
  (`agc-cargo-config.toml`, `rust-linux-packages.json`); the pinned
  `ragc-core`/`ragc-common` sources themselves are extracted from that closure
  into `vendor/ragc-core` and `vendor/ragc-common`, so no build step fetches
  the git dependency.
- Source archives carry the dependency license files
  ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)). `vendor/pruned-paths.json`
  records every omitted path (unused test fixtures, old binding copies, unbuilt
  payloads); a size-regression check holds the source payload to the registry's
  10 MB default limit.
- The mirrors under `runtime/` ship the first-party sources frozen as
  packaged at the extraction commit (they are refreshed in the **source
  repository** by its packaging tool; see [PROVENANCE.md](PROVENANCE.md));
  no build step in this repository mutates them.

### Stage cache and identity

On first use, `xsa` extracts the embedded stages atomically below
`${XDG_CACHE_HOME:-$HOME/.cache}/xsa/<manifest-sha256>/` and checks every file
against its embedded SHA-256 before any stage runs. A damaged cache directory
must be removed explicitly; the binary never silently repairs it.

Bin/tape builds journal the tree they came from as the first line of
`<scratch>/xsa-build.log`:

```
XSA_SOURCE git_commit=<sha> git_dirty=<0|1> branch=<name>
```

(`unknown` fields when no checkout is visible, e.g. an installed bundle). The
installed `MANIFEST.sha256` sidecar records a `source_sha256` digest over the
exact first-party source bytes the build compiled; in a checkout a mismatch
refuses with `XSA_STALE_SOURCE_REFUSED` (escape hatches for intentionally
historical builds: `--allow-stale-source` or `XSA_ALLOW_STALE_SOURCE=1`,
journaled as `XSA_STALE_ACCEPTED`). A stale binary never silently gains a
capability it predates (`XSA_FEATURE_REFUSED`).

Know which binary you are running:

```sh
xsa version --json                       # build, source and bundle identity
xsa install --versioned ~/.cargo/bin     # installs xsa-<sha12>; never replaces xsa
```

## Tests

Rust unit/integration tests (includes format, oracle and invariance suites):

```sh
cargo test --release --locked --bin xsa
```

Current baseline for this repository: **271 passed / 0 failed / 2 ignored**.
The five failures that were pre-existing at the source commit were fixed
against the current contracts at extraction (no coverage weakened): the
retired `--skip-fit-check` / `--wit-ram-gb` / `--finish-as-gb` knobs now have
tests asserting their parse-and-no-op back-compat behavior (`chain`), the
consult row bit-2/bit-5 independence test drives the encoder's computed
`excluded` parameter (`qlite::consult_tests`), and the forward dense-starts
fixture writes the `typemeta` header the compact columns require
(`build_pfp::forward`). The two ignored tests are qualification-only (they
need `PFP_ORACLE_RAW`/`PFP_ORACLE_COLUMNS` or the 100 GB pile container).
Investigate any *new* failure before proceeding.

Python end-to-end and byte-chain gates against a built binary:

```sh
python3 tests/pfp_byte_chain.py    target/release/xsa   # byte PFP leaf/recursive differential pins
python3 tests/build_pfp.py        target/release/xsa
python3 tests/build_pfp_resume.py target/release/xsa
python3 tests/token_prefix_limit.py target/release/xsa   # token-build bounded-window guard
```

The token/consult gates (`token_prefix_limit.py`, `token_view.py`,
`consult_token.py`, `consult_token_summary.py`) and the
W78B fixture generator `w78b_tokenizer_fixtures.py` run against accepted
A3/tokenizer assets whose locations come from `XSA_TEST_*` environment
variables (for example `XSA_TEST_A3_MANIFEST`, `XSA_TEST_TOKENIZER`,
`XSA_TEST_TOKENIZER_CONFIG`, `XSA_TEST_CANONICAL_VECTORS`,
`XSA_TEST_A3_REPORT`, `XSA_TEST_A3_T2_MANIFEST`,
`XSA_TEST_A3_FRAMING_PROBE`, `CONSULT_TOKEN_IDX`); the consult scripts also
accept the A3 XSTK3 container as `argv[2]`. Without those assets the gates
print `SKIP` and exit 0; the fixture generator instead refuses with an
explicit argument error — no hardcoded sandbox path exists.

Installation-level qualification (relocated binary, fresh `HOME`, no XSA
environment, end-to-end publication, source audit, damaged-stage rejection,
manifest reblessing rejection, developer override) was performed against
the extracted binary in the source repository before this extraction; its
gate records remain there (see [PROVENANCE.md](PROVENANCE.md)).

### Optional qualification verifiers

`stream_vs_bwt`, `sa_check`, `sxi_text_audit`, `phi_inverse_heads` and
`rpfbwt_endpoints` arbitrate published artifacts offline; no `xsa` route
executes them, so they are opt-in at build time:

```sh
XSA_BUILD_QUALIFIERS=1 cargo build --release --locked ...
```

## No hidden flags

- **No environment-variable resource policy or cap selector exists.** The
  operator resource policy (see [PERFORMANCE.md](PERFORMANCE.md)) removed
  arbitrary fixed output/scratch/RSS/wall caps; `--cap-profile` is refused
  with `TOKEN_INDEX_CAP_PROFILE_RETIRED`. Admission control is physical:
  projected scratch + output must fit the target filesystem's real free space
  at a documented 110% margin (`TOKEN_INDEX_FREE_SPACE_REFUSED` otherwise).
- Developer-only overrides are named, journaled and never change answers:
  `XSA_TRACE=1` (per-stage wall journal), `XSA_TOOLS` (native tool directory
  override), `--allow-drift` (external tool override escape).
- Build behavior switches that existed historically are refused by name
  rather than silently repurposed (for example the retired row-pipe options
  `--shards`/`--scanners`/`--consumers`, `--range-summaries`,
  `--naming=typed`, explicit `XSA_M20_LOOKUPS` on raw builds).
- Forward-only formats: this build reads exactly SXI2 v10 (byte) and XSTK3 v3
  (token). Older shapes are refused by name with the rebuild instruction;
  there is no `--legacy-*` escape hatch.
- **Post-pack cleanup is automatic.** A successful `xsa token-build` removes
  its retained generated S4/docs scratch (`docs.spool`, `s4/wavelet.bin`,
  `s4/samples_s3.bin`) after publish; there is no flag or environment switch,
  and failure paths keep scratch intact. Operator decision: `/mnt/nvme1n1` is
  allowed for scratch and verifier scratch, and `/mnt/nvme2n1` remains
  allowed.
