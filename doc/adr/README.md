# Architecture Decision Records

An ADR captures a single architecturally significant decision: the context that
forced it, the choice made, and the consequences I accept.

## When to write one

Write an ADR when a decision is **hard to reverse** or **shapes everything
downstream** — anything a future contributor would otherwise have to
reverse-engineer from the code and wonder "why on earth is it like this?"

Examples for `conduit`: the zero-dependency rule, the order-book data structure,
the memory-ownership model for the parse path, big-endian decode strategy,
threading model. *Not* an ADR: renaming a variable, a bug fix, a local
refactor.

## Lifecycle

Every record carries a **Status**. There's no proposal step — I write an ADR
once the call is made, so it starts **Accepted** and stays there until a later
decision changes it:

- **Accepted** — in force. The current truth.
- **Superseded by [ADR-NNNN](NNNN-title.md)** — replaced by a later decision.
- **Deprecated** — no longer relevant, and not replaced.

ADRs are **append-only and immutable once written.** You don't edit the decision
out of history — you write a new ADR that supersedes it, and link the two
(old → `Superseded by`, new → `Supersedes`). The record of *why I used to think
differently* is the whole point.

## Mechanics

- Filename: `NNNN-kebab-case-title.md`, zero-padded four-digit number, monotonic.
- Copy [`template.md`](template.md) to start.
- `0001` is the decision to keep ADRs at all — the convention bootstraps itself.

## Index

| # | Title | Status |
| --- | --- | --- |
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-zero-dependency-core.md) | Zero-dependency core | Accepted |
