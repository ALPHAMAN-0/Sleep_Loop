# 4. Solution strategy

The system is a closed loop. It has a fixed goal, a fixed sequence of steps, an automatic check and a memory on disk. Each choice below links to the ADR that records it.

**Evidence:** `loop.py`, `README.md`, `VISION.md`, `RULES.md`

| Goal or problem | Approach | Decision |
|---|---|---|
| Produce candidate fixes without a model or an API key | A deterministic ladder of four candidate fixes in `Maker.CANDIDATES`. It is a stand-in for the model-based maker that the README describes for production. | [ADR-0002](../04-adr/0002-plain-python-stdlib-no-manifest.md) |
| Decide pass or fail the same way every time | A deterministic gate: parse, lint, then the full pytest suite, in that order. | [ADR-0003](../04-adr/0003-deterministic-quality-gate.md) |
| Keep the target safe during an attempt | A temporary copy of the target files for each attempt. | [ADR-0004](../04-adr/0004-throwaway-copy-per-attempt.md) |
| Remember failures across runs | Learned rules as bullets in `RULES.md`, read back with a regular expression. | [ADR-0005](../04-adr/0005-learned-rules-in-rules-md.md) |
| Keep a person in charge of the merge | A proposal file and a notification. The loop never merges. | [ADR-0006](../04-adr/0006-propose-never-merge.md) |
| Keep the project simple to set up | Plain Python and Bash scripts with the standard library. No manifest, no package install. | [ADR-0002](../04-adr/0002-plain-python-stdlib-no-manifest.md) |
| Decide the structure | One single-agent loop is the default. `fleet.py` shows a multi-agent shape but does not run one. | README section 4, [section 5](05-building-block-view.md) |

How the quality goals in [section 1](01-introduction-and-goals.md) are met:

- Reliability (never change the target, never merge): the attempt works on a copy, and `_open_pr` writes only the proposal file.
- Functional suitability (deterministic checks): `Checker.gate` returns a failure before any proposal is written.
- Maintainability (persistent rules): `append_rule` writes each failure to `RULES.md`, and `SingleAgentLoop.__init__` reads them back.
- Portability (no network): the code makes no network calls.

The decision register is in [section 9](09-architecture-decisions.md).
