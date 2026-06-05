# 0002. Zero-dependency core

- **Status:** Accepted
- **Date:** 2026-06-05

## Context

`conduit` parses ITCH 5.0 and reconstructs the full order book on a
latency-critical path: a day's feed is 5–8 GB of variable-length binary messages,
and the parse/book-build loop runs over every one of them. Two properties matter
more here than developer convenience:

- **Predictable latency.** A dependency I don't control can allocate, lock, or
  take a slow path I never see until it shows up in a tail-latency percentile.
- **Auditability and supply-chain control.** Every line on the hot path should be
  one I can read, profile, and account for. Pulling a library into the
  parse/book-build path imports its transitive tree and its failure modes.

The decode work itself — big-endian integers, fixed-point prices, a handful of
message layouts — is small and well-specified by the Nasdaq spec. It does not
need a general-purpose library.

## Decision

I will keep the core parser and order-book builder free of runtime
dependencies. The standard library and `mmap` for file I/O are the ceiling on the
hot path. Test and benchmark dependencies (GoogleTest/Catch2, Google Benchmark)
are permitted but confined to `tests/` and benchmark targets — they never link
into the core. The build runs with `-Wall -Wextra -Wpedantic -Werror`; warnings
are not suppressed, and no library is introduced into the parse/book-build path
to make progress.

## Consequences

- Full control over allocation, layout, and latency on the path that defines the
  product; nothing to audit but my own code.
- I reimplement small utilities (endian decode, fixed-point handling, buffer
  management) instead of importing them. This is deliberate, bounded work, not a
  standing cost — the surface is fixed by the spec.
- `-Werror` means a compiler upgrade can break the build on new diagnostics. I
  accept that as the price of warning hygiene and fix at the source rather than
  suppress.
- This decision is foundational; relaxing it later would mean revisiting the
  reason the project exists. A change requires a superseding ADR, not a quiet
  exception.
