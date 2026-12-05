# 4. Solution strategy

The system is a closed loop. It has a fixed goal, a fixed set of steps, an automatic check, and a memory on disk. Each choice below links to the ADR that records it.

| Area | Choice | Record |
|---|---|---|
| Language and packaging | Plain Python 3 scripts with the standard library. No manifest. | [ADR-0002](../adr/0002-plain-python-stdlib-no-manifest.md) |
| Maker | A deterministic ladder of four candidate fixes in `Maker.CANDIDATES`. It is a stand-in for the model-based maker the README describes for production. | [ADR-0002](../adr/0002-plain-python-stdlib-no-manifest.md), [ADR-0003](../adr/0003-deterministic-quality-gate.md) |
| Checker | A deterministic gate: parse, lint and pytest, in that order. | [ADR-0003](../adr/0003-deterministic-quality-gate.md) |
| Isolation | A temporary copy of the target for each attempt. | [ADR-0004](../adr/0004-throwaway-copy-per-attempt.md) |
| Memory | Learned rules as bullets in `RULES.md`, read back by regular expression. | [ADR-0005](../adr/0005-learned-rules-in-rules-md.md) |
| Outcome | A proposal file and a notification. No merge. | [ADR-0006](../adr/0006-propose-never-merge.md) |
| Structure | One single-agent loop is the default. `fleet.py` shows a multi-agent shape but does not run one. | README.md section 4, [§5](05-building-block-view.md) |

The decision register is in [§9](09-architecture-decisions.md).
