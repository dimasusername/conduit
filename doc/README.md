# Documentation

Docs live in the repo and ship in the same pull request as the code they
describe. A doc that drifts is worse than no doc; co-location and PR review are
the only forces that keep them honest. Treat docs like code — version them,
review them, lint them.

## Map

| Where | What | Audience |
| --- | --- | --- |
| `README.md` (root) | Purpose, hard constraints, ITCH 5.0 protocol notes | Anyone landing here first |
| `doc/adr/` | Architecture Decision Records — *why* I chose what I chose | Anyone about to change a load-bearing decision |
| `CLAUDE.md` (root) | Build/test commands and agent guardrails | Tooling and agents |

As the codebase grows, prefer the four [Diátaxis](https://diataxis.fr/) buckets
and keep them unmixed:

- **Reference** — exhaustive, lookup-oriented (e.g. the ITCH message-field
  tables). Generated from source where possible.
- **How-to** — task recipes (build, run against a sample file, profile the hot
  path).
- **Explanation** — design rationale and background. ADRs are the durable,
  decision-shaped slice of this; longer-form design notes can live in
  `doc/design/` when they appear.
- **Tutorial** — a guided first run. Add only when there's an audience for it.

## Conventions

- Markdown, wrapped at ~80 columns to keep diffs readable.
- Mermaid for diagrams — it renders inline on GitHub and diffs as text, so no
  binary images rotting in the tree.
- One decision per ADR; ADRs are immutable once written (see
  [`adr/README.md`](adr/README.md)).
