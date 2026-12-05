# 9. Architecture decisions

Each decision has its own file in [../adr/](../adr/README.md). Accepted records are never rewritten. A later decision supersedes them.

| ADR | Title | Status | Affects |
|-----|-------|--------|---------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | All records |
| [0002](../adr/0002-plain-python-stdlib-no-manifest.md) | Plain Python scripts using the standard library, no package manifest | accepted | [§2](02-architecture-constraints.md), [§4](04-solution-strategy.md) |
| [0003](../adr/0003-deterministic-quality-gate.md) | Deterministic quality gate instead of a model judge | accepted | [§5](05-building-block-view.md), [§10](10-quality-requirements.md) |
| [0004](../adr/0004-throwaway-copy-per-attempt.md) | Each attempt runs in a throwaway copy of the target | accepted | [§6](06-runtime-view.md), [§8](08-crosscutting-concepts.md) |
| [0005](../adr/0005-learned-rules-in-rules-md.md) | Learned rules are stored in RULES.md | accepted | [§8](08-crosscutting-concepts.md), [§11](11-risks-and-technical-debt.md) |
| [0006](../adr/0006-propose-never-merge.md) | The loop proposes fixes and never merges them | accepted | [§1](01-introduction-and-goals.md), [§6](06-runtime-view.md) |
