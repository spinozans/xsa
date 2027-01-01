# Provenance

## Source

| | |
|---|---|
| source repository | `sxgc` (local checkout at `/home/erikg/sxgc`) |
| candidate commit | **`addd1131`** (`addd11310f675c97301d09d84fcded3bd2d878d1`) |
| commit subject | `receipt: W14-W17 S3 efficiency and unification integration` |
| integrated product state | main through `c857964d` (W17: GOR + raw-Q unification merged onto the W16-A one-stage/17-bit-spool/fused-A-B base) |

The candidate commit is the receipt landing of the W14–W17 efficiency and
unification wave (A3/100 MB/1 GB/10 GB token pins, guard baseline, and the
recorded unification status including the byte-product disk blocker). All
measurements, formats, commands and pins described in this documentation set
were read from the tree and receipts at that commit.

## Extraction note

This repository is the standalone extraction of the XSA product from `sxgc`.
Its initial commit on `main` is the extraction commit; the working tree was
populated from the candidate commit as follows:

- `src/`, `runtime/`, `vendor/`, `tests/`, `build.rs`,
  `build_tools.py`, `Cargo.toml`, `Cargo.lock` and `LICENSE` were copied from
  `xsa/` at `addd1131` (the package root is this repository's root).
- The `agc2flat` dependency was copied to `agc2flat/` (sources, tests and
  manifest; no build artifacts) and changed from an out-of-package path to a
  path inside the repository (a workspace member of the root workspace); its
  pinned `ekg/ragc` git dependency was replaced by the vendored sources
  `vendor/ragc-core` and `vendor/ragc-common`, extracted from the
  already-shipped `vendor/agc-cargo.tar.xz` closure, so every build from a
  checkout, a clone or the `git archive` source tarball is self-contained and
  offline. (`cargo package`/`publish` itself still cannot carry the private
  path dependencies under cargo's packaging model — the limitation the source
  repository recorded when it deferred the inlining decision; see
  [BUILDING.md](BUILDING.md).)
- The README and documentation set in this repository root replace the
  source repository's research-tree documents; `xsa readme` and
  `xsa algorithm` embed this repository's `README.md` and `TAPE_VISION.md`.
- Path and outside-repository references were fixed to the extracted layout
  (package include list, the `agc2flat`/`ragc` paths, the AGC-adapter and
  tokenizer test fixture paths, the embedded doc paths, and the test
  scripts' repository-root anchoring). No behavior, format, refusal name or
  pinned digest changed: the acceptance pins in [FORMATS.md](FORMATS.md) are
  the source repository's pins, and they were re-checked against this
  repository's binary at extraction time.
- The source repository's research materials — gates, receipts, wave memos
  and history documents — are deliberately **not** reproduced here; they
  remain unchanged and read-only in `sxgc`. The research replay/study
  scripts and historical receipts that the copied `tests/` tree carried,
  and the research-only `pfp/` Rust crate (the AMENDMENT R tape-reader
  producer — a standalone oracle binary that the product build never
  references), were removed in the cleanup commit: this repository keeps
  only the self-contained functional tests its documentation names, plus
  the fixtures they and the cargo test suite require. The removed materials
  remain in the source repository for provenance.

At the extraction the 100 GB token validation had completed: exact logical
pin `8d2860f4…`, wall 16,182 s (the 1 GB / 10 GB exact pins had already been
checked to completion before and independently of it). The documentation
was drafted by read-only inspection of the candidate commit (`git show` of
the named files; no checkout, no build, no source mutation of `sxgc`), and
all measurements, formats, commands and pins described there were read from
the tree and receipts at that commit. The drafts are deliberately
**current-version-focused and self-contained**: they document the two
current artifacts (byte SXI2 v10, token XSTK3 v3) and the current one-path
machine, superseded formats appear only as documented refusals, and no
1 TB or Pile-scale run exists or is authorized.

## Source files read for this extraction

- `docs/xstk3-token-virtual-end-format.md` (XSTK3 v3 normative spec)
- `docs/byte-front-end-adapter-w14c.md`, `docs/w14d-generic-ordered-record-sink.md`,
  `docs/w14e-pass-fusion-radix.md` (byte adapter, GOR sink, radix/pass design)
- `docs/resource-policy.md` (operator resource policy, cgroup controls,
  1 TB projections)
- `xsa/INSTALL.md`, `xsa/Cargo.toml`, `xsa/src/main.rs` (build/install, CLI)
- `xsa/src/symbol_expansion.rs`, `xsa/src/qlite.rs`, `xsa/src/token_view.rs`
  (alphabet/tape/expansion, byte query kernel, token query)
- `TAPE_VISION.md`, `MACHINE_LAW.md`, `README.md`, `LICENSE` (algorithm,
  laws, overview, license)
- `xsa/vendor/native-provenance.json`, `rust-linux-packages.json`,
  `agc-cargo-config.toml`, and the license files carried in
  `vendor/native.tar.xz` / `vendor/agc-cargo.tar.xz`
- `gates/receipts/architecture-b/token-space-index/xstk3-s3-efficiency-w14-w17/`
  (W14–W17 receipt: performance, pins, unification status)
- `gates/receipts/architecture-b/token-space-index/xstk3-rebuilds-1g-10g-100g/`
  (1 GB / 10 GB / 100 GB rebuild ladder)
- `gates/receipts/pfp-scale/100g-product.md` (byte 100 GB SXI2 product)
