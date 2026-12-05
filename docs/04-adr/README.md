# Architecture Decision Records

This folder records the significant technical decisions of Sleep_Loop in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-plain-python-stdlib-no-manifest.md) | Plain Python scripts using the standard library, no package manifest | accepted | 2026-07-17 |
| [0003](0003-deterministic-quality-gate.md) | Deterministic quality gate instead of a model judge | accepted | 2026-07-17 |
| [0004](0004-throwaway-copy-per-attempt.md) | Each attempt runs in a throwaway copy of the target | accepted | 2026-07-17 |
| [0005](0005-learned-rules-in-rules-md.md) | Learned rules are stored in RULES.md | accepted | 2026-07-17 |
| [0006](0006-propose-never-merge.md) | The loop proposes fixes and never merges them | accepted | 2026-07-17 |

The dates are the earliest git evidence for each decision. ADRs 0002 to 0006 were backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. See [template.md](template.md) for the blank record.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and add it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
