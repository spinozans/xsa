# TAPE_VISION — the algorithm the build implements

The operator-approved design, consolidated and current. `xsa build` and
`xsa token-build` implement this chain over alphabets of any type; the
machine is held to it. One public builder per artifact; the workspace and
thread settings change the schedule, never what gets sorted.

## The chain

1. **Parse and name.** One sequential parse of the immutable corpus. Keep
   dictionary phrases by reference. Deduplicate, assign IDs in lexical
   order, and count occurrences in bounded pieces. The new tape `P` is those
   integer IDs **in original order**. Storing an ID tape is intended; storing
   another copy of the raw text is not. The parse is the tape.

2. **Sort suffixes of `P`.** These are suffixes starting at phrase
   boundaries — not one sort record per symbol of the corpus. When another
   level is warranted, its input is this ID tape: sort at the smaller level
   and induce back down.

3. **Expand by prefix-free representative.** Under the PFP convention, each
   suffix has a representative ending at the next trigger including the
   overlap (the virtual END is handled explicitly). Distinct eligible
   representatives are prefix-free, so their dictionary order *is* their
   final group order; within an equal group, the already-sorted next-parse
   suffixes decide. Representative order is established as dictionary work —
   never by comparing text suffixes for every occurrence. This is the PFP
   ordering guarantee; a changed trigger or forced boundary needs its own
   justification, not just the PFP name.

4. **Stream in final order.** Exact counts — never samples — size bounded key
   ranges that concatenate in order; there is no global suffix merge. The
   expansion refines the parse-owned offsets by MSD prefix radix into the
   full suffix permutation, carries adjacent LCP across seams, and streams
   `(position, LCP, predecessor)` — including the virtual END row — to the
   artifact writer. No full suffix-array spool is materialized.

## The recursion — the parse of the parse

The parse is a text (of IDs, in order). Repeated blocks in the corpus are
repeated ID-sequences in the parse; to find them, **parse the parse** — the
same streaming trigger over ID k-mers. A block that occurs M times becomes
one level-2 entry with M integer occurrences. Condensation compounds per
level; each level divides by the phrase length, so the onion shrinks fast.

**The census decides the level, once per corpus, by measurement.** The
level-2 streaming parse over level 1 costs minutes and is its own feasibility
study: its dictionary size and phrase lengths are the yield. If the blocks
are there, the suffix order is established at that level and the induction
expands back down (level N → level 1 → corpus). No per-row code path ever
decides anything; level selection is a one-time corpus-level measurement.

## The laws (all non-negotiable)

- **ONE MODE.** Every phase's resident set = the workspace dial + O(1)
  buffers, at every scale. No phase holds a corpus- or
  dictionary-proportional structure in RAM — the parse seeds, the sorts
  consume. Proof: the same container, byte-identical, at different workspace
  dials, with per-phase peak RSS asserted.
- **NO STORED BYTES.** The corpus is the only copy of the text. Every file
  the machine writes is positions, IDs and references. The one permitted
  exception is the parse's own alphabet materialized once per level: a
  dictionary-content (type/vocab) file, one entry per distinct phrase, IDs in
  lexical order, journaled by hash and scratch-scoped — the same object every
  tokenized pipeline stores. Its win is access locality, never size.
- **NO-CROSS FOR DOCUMENT CONTEXT.** Suffix order is over one finite stream
  with one virtual END. The document map supplies starts and **clamps**
  document context; it never inserts separators or terminators into the
  stream and never changes suffix order.
- **THE TRIGGER.** A fixed set of complete windows (byte level: the
  modulo-31 hash on 8 bytes). Accept *every* occurrence, including
  overlapping hits. I/O sizes never force logical cuts.
- **NO DECISIONS IN THE BLADE.** Uniform strokes; no per-row branches on
  scale, alphabet, or format.
- **NO SIGNALS.** Files and exit codes. Refusals die with numbers, by name.
- **THE PROOF STRUCTURE.** The brute oracle at fixture scale; byte-identity
  against the trusted machine at reference scale; invariance digests
  (band-size- and dial-invariant outputs); denominators on every number.

## How to tell whether code implements this design

A matching index checks **the result**, not the name of the algorithm. In
qualification, identify the actual sort calls and their input units:
dictionary keys/representatives, parse positions at each level, or raw
symbols. Account separately for dictionary-offset visits and final emitted
rows. Change the workspace on the same small input to force more output
ranges: more ranges must **not** trigger another full corpus or full
dictionary-offset walk per range. Check the emitted order, ties, seam LCPs
and END handling against a small independent oracle. These are development
checks, never extra passes inside an ordinary build.

## Current status

Items 1–4 run as one command on both artifact paths, with dial-invariance
pinned and the ordered-record seam (position, LCP, predecessor) feeding thin
serializers. Measured current-binary builds: 100 MB / 1 GB / 10 GB with
exact logical pins; those 1 GB / 10 GB pin checks completed independently
of the 100 GB validation, which is complete: exact logical pin `8d2860f4…`,
wall 16,182 s (4 h 29 m 42 s). The remaining scale target is Pile-class
(~1 TB) input, which is gated on the measured ladder and the open items in
[PERFORMANCE.md](PERFORMANCE.md) — a target, never a launch instruction.
