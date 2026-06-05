# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-06-05

## Context

`conduit` is starting from a bare skeleton and will accumulate decisions that are
expensive to reverse — data-structure choices in the hot path, the
memory-ownership model, the dependency policy. Six months on, the reasoning
behind any one of these is invisible in the code: the source shows *what* I did,
never *why*, nor which alternatives I rejected and on what grounds. That context
otherwise survives only in memory and in scattered commit messages, and both rot.

## Decision

I will record architecturally significant decisions as Architecture Decision
Records: numbered Markdown files in `doc/adr/`, one decision each. Records are
immutable once written; a decision that changes is captured by a new ADR that
supersedes the old one. The process is described in [`README.md`](README.md).

## Consequences

- The rationale for load-bearing decisions lives next to the code, versioned and
  reviewed in the same pull request that enacts them.
- Writing one is a small, deliberate tax at decision time — paid by whoever makes
  the call, repaid to everyone who later wonders why.
- When a change touches a recorded decision, there's an obvious checkpoint —
  does this need a superseding ADR? — so drift surfaces deliberately instead of
  slipping in silently.
