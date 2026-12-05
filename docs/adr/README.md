# Architecture Decision Records

Decisions that shape Sleep_Loop. Each record is one file. Accepted records are never rewritten; a later decision supersedes them with a new record. The format is described in [template.md](template.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-plain-python-stdlib-no-manifest.md) | Plain Python scripts using the standard library, no package manifest | accepted | unknown |
| [0003](0003-deterministic-quality-gate.md) | Deterministic quality gate instead of a model judge | accepted | unknown |
| [0004](0004-throwaway-copy-per-attempt.md) | Each attempt runs in a throwaway copy of the target | accepted | unknown |
| [0005](0005-learned-rules-in-rules-md.md) | Learned rules are stored in RULES.md | accepted | unknown |
| [0006](0006-propose-never-merge.md) | The loop proposes fixes and never merges them | accepted | unknown |

All ADRs in this table are backfilled. They were reconstructed from the code on 2026-12-05, and their dates are `unknown` because no repo file records when the decisions were made.
