# 9. Architecture decisions

Each decision has its own MADR file in [../04-adr/](../04-adr/README.md). Accepted records are never rewritten; a later decision supersedes them.

**Evidence:** `docs/04-adr/`

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-plain-python-stdlib-no-manifest.md) | Plain Python scripts using the standard library, no package manifest | accepted | 2026-07-17 |
| [0003](../04-adr/0003-deterministic-quality-gate.md) | Deterministic quality gate instead of a model judge | accepted | 2026-07-17 |
| [0004](../04-adr/0004-throwaway-copy-per-attempt.md) | Each attempt runs in a throwaway copy of the target | accepted | 2026-07-17 |
| [0005](../04-adr/0005-learned-rules-in-rules-md.md) | Learned rules are stored in RULES.md | accepted | 2026-07-17 |
| [0006](../04-adr/0006-propose-never-merge.md) | The loop proposes fixes and never merges them | accepted | 2026-07-17 |
