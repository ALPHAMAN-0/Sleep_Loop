# Requirements Traceability Matrix

The requirements come from [README.md](../../README.md), [VISION.md](../../VISION.md) and [SKILL.md](../../SKILL.md), or are inferred from the code (the Source column says which). They were traced on 2026-12-06 against commit `cc8f6d1`; the code last changed in commit `0d7156a`. Tests are read from the code and were not run.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | `slugify()` lowercases text and trims surrounding whitespace. | VISION.md | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md) | `target/string_utils.py` (lowercases only), `loop.py` (`Maker.CANDIDATES`) | `target/test_string_utils.py` (test_basic, test_strip_whitespace) | Partial |
| FR-02 | Runs of spaces or underscores become one hyphen. | VISION.md | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md) | `target/string_utils.py` (turns each space into a hyphen, ignores underscores), `loop.py` (`Maker.CANDIDATES`) | `target/test_string_utils.py` (test_underscores_and_spaces) | Partial |
| FR-03 | Characters other than a-z, 0-9 and hyphen are dropped. | VISION.md | [§5](../02-arc42/05-building-block-view.md) | Not in `target/string_utils.py`. A candidate exists in `loop.py` (`Maker.CANDIDATES`), but it is never applied to the target. | `target/test_string_utils.py` (test_drops_punctuation) | Not implemented |
| FR-04 | Runs of hyphens collapse to one, and there are no leading or trailing hyphens. | VISION.md | [§5](../02-arc42/05-building-block-view.md) | Not in `target/string_utils.py`. A candidate exists in `loop.py` (`Maker.CANDIDATES`), but it is never applied to the target. | `target/test_string_utils.py` (test_collapses_hyphens, test_no_edge_hyphens) | Not implemented |
| FR-05 | The loop tries candidate fixes in a fixed order until one passes the gate or the candidates run out. | README.md | [§6](../02-arc42/06-runtime-view.md#scenario-1-a-run-that-fails-learns-and-then-passes), [ADR-0003](../04-adr/0003-deterministic-quality-gate.md) | `loop.py` (`SingleAgentLoop.run`, `Maker.propose`) | None (no automated test) | Implemented |
| FR-06 | Each failed strategy is recorded as a rule in `RULES.md`. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0005](../04-adr/0005-learned-rules-in-rules-md.md) | `loop.py` (`append_rule`) | None (no automated test) | Implemented |
| FR-07 | Strategies recorded as failed are not tried again on later runs. | README.md | [§6](../02-arc42/06-runtime-view.md#scenario-2-a-later-run-skips-recorded-dead-ends), [ADR-0005](../04-adr/0005-learned-rules-in-rules-md.md) | `loop.py` (`SingleAgentLoop.__init__`, `learned_rules`, `Maker.propose`) | None (no automated test) | Implemented |
| FR-08 | A passing fix is written to a proposal file, and the target file is not changed. | README.md, VISION.md | [§1](../02-arc42/01-introduction-and-goals.md), [ADR-0006](../04-adr/0006-propose-never-merge.md) | `loop.py` (`SingleAgentLoop._open_pr`) | None (no automated test) | Implemented |
| FR-09 | The gate checks parse, then lint, then the full test suite. | VISION.md, README.md | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-deterministic-quality-gate.md) | `loop.py` (`Checker.gate`) | None (no automated test) | Implemented |
| FR-10 | Each attempt runs in a throwaway copy of the target files. | README.md, VISION.md | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-throwaway-copy-per-attempt.md) | `loop.py` (`SingleAgentLoop._worktree`) | None (no automated test) | Implemented |
| FR-11 | Progress and results are printed and appended to a notifications log. | README.md | [§8](../02-arc42/08-crosscutting-concepts.md#logging-and-notifications) | `loop.py` (`notify`) | None (no automated test) | Implemented |
| FR-12 | A scheduler can start the loop through a script. | README.md | [§7](../02-arc42/07-deployment-view.md) | `run_loop.sh` | None (no automated test) | Partial |
| FR-13 | The maker reads VISION.md and SKILL.md on every run. | README.md (section 3c) | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `loop.py` (`Maker.__init__`) | None (no automated test) | Partial |
| FR-14 | A fleet of research, engineering and QA agents runs under an orchestrator. | README.md (section 4) | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `fleet.py` (`FleetOrchestrator`) | None (no automated test) | Partial |
| FR-15 | A candidate with trailing whitespace on any line, or with the text `eval(`, is rejected before the tests run. | VISION.md, `loop.py` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-deterministic-quality-gate.md) | `loop.py` (`Checker.gate`) | None (no automated test) | Implemented |
| FR-16 | When every candidate has failed, the loop records a give-up notice and exits with code 1. | Inferred from code | [§6](../02-arc42/06-runtime-view.md#scenario-3-every-candidate-has-failed), [§11](../02-arc42/11-risks-and-technical-debt.md) | `loop.py` (`SingleAgentLoop.run`, `sys.exit` in the main block) | None (no automated test) | Partial |

Notes on the Partial and Not implemented rows:
- **FR-01 and FR-02**: the target stub only partly meets these rules. It does not trim whitespace, and it does not handle underscores.
- **FR-03 and FR-04**: the `slugify()` rules are not in `target/string_utils.py`. The fix is a candidate in `loop.py`, but no run writes it into the target. This is intentional for the demo.
- **FR-12**: `run_loop.sh` runs the loop. The schedule exists only as a cron example in a comment. No schedule file is in the repository.
- **FR-13**: the maker loads both files into attributes, but `propose` never reads them.
- **FR-14**: the orchestrator only prints three messages. Engineering and QA are created but never called.
- **FR-16**: the give-up notice is unreachable when `Maker.propose` raises `RuntimeError`. See [§11](../02-arc42/11-risks-and-technical-debt.md), R1.

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | A run needs no network access and no API key. | README.md | [§10](../02-arc42/10-quality-requirements.md), [ADR-0002](../04-adr/0002-plain-python-stdlib-no-manifest.md) | `loop.py` (`Maker`, a fixed list), no network calls in the code | None (no automated test) | Implemented |
| NFR-02 | Each run stops after `MAX_ATTEMPTS` attempts. | Inferred from code | [§11](../02-arc42/11-risks-and-technical-debt.md) (R1) | `loop.py` (`MAX_ATTEMPTS`, `SingleAgentLoop.run`) | None (no automated test) | Partial |
| NFR-03 | A failed attempt leaves no files behind in the repository. | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [ADR-0004](../04-adr/0004-throwaway-copy-per-attempt.md) | `loop.py` (`SingleAgentLoop._worktree`, `finally` block in `SingleAgentLoop.run`) | None (no automated test) | Implemented |

NFR-02 is partial. With four candidates, once all four names are in the failed set, `Maker.propose` raises `RuntimeError`. The loop then ends by exception and never sends its give-up notice (see FR-16).

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 19 (16 FR, 3 NFR) |
| With an automated test | 4 (FR-01 to FR-04, all tests of `slugify()`) |
| Implemented / Partial / Not implemented / Unverified / Removed | 10 / 7 / 2 / 0 / 0 |

By reading the code, five of the six tests in `target/test_string_utils.py` fail on the committed stub. Only `test_basic` should pass. This was not run.

## Gaps

- **No automated test:** 15 requirements. Everything except FR-01 to FR-04 has no test: the loop, the gate, the memory, the proposal, the worktree, the notifications, the fleet and the runner script.
- **Stated but not implemented:** FR-03 and FR-04.
- **Partial:** FR-01, FR-02 (the target stub only partly meets them), FR-12 (the cron schedule is not in the repository), FR-13 (the maker does not use `VISION.md` or `SKILL.md`), FR-14 (the fleet does not run engineering or QA work), FR-16 and NFR-02 (the give-up path is not reachable once every candidate has failed).
- **Unverified:** none.

New rows in this update: FR-15 (the lint checks in the gate) and FR-16 (the give-up path). No ID was renumbered or reused.
