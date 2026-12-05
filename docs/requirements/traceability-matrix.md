# Requirements traceability matrix

## Sources and status legend
Requirements come from [README.md](../../README.md), [VISION.md](../../VISION.md) and [SKILL.md](../../SKILL.md), or are inferred from the code. The source column says which.

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says. |
| Partial | Some of the requirement is in the code. The rest is missing or only described. |
| Not implemented | Described in the docs, but missing from the code. |
| Unverified | Cannot be decided from reading the code. |

Verification names a test file in the repo, or says "None (no automated test)". Tests are read from the code and were not run.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | `slugify()` lowercases text and trims surrounding whitespace. | VISION.md | [§5](../architecture/05-building-block-view.md), [§10](../architecture/10-quality-requirements.md) | `target/string_utils.py` (lowercases only), `loop.py` (`Maker.CANDIDATES`) | `target/test_string_utils.py` (test_basic, test_strip_whitespace) | Partial |
| FR-02 | Runs of spaces or underscores become one hyphen. | VISION.md | [§5](../architecture/05-building-block-view.md), [§10](../architecture/10-quality-requirements.md) | `target/string_utils.py` (turns each space into a hyphen, ignores underscores), `loop.py` (`Maker.CANDIDATES`) | `target/test_string_utils.py` (test_underscores_and_spaces) | Partial |
| FR-03 | Characters other than a-z, 0-9 and hyphen are dropped. | VISION.md | [§5](../architecture/05-building-block-view.md) | Not in `target/string_utils.py`. A candidate exists in `loop.py` (`Maker.CANDIDATES`), but it is never applied to the target. | `target/test_string_utils.py` (test_drops_punctuation) | Not implemented |
| FR-04 | Runs of hyphens collapse to one, and there are no leading or trailing hyphens. | VISION.md | [§5](../architecture/05-building-block-view.md) | Not in `target/string_utils.py`. A candidate exists in `loop.py` (`Maker.CANDIDATES`), but it is never applied to the target. | `target/test_string_utils.py` (test_collapses_hyphens, test_no_edge_hyphens) | Not implemented |
| FR-05 | The loop tries candidate fixes in a fixed order until one passes the gate or the candidates run out. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-deterministic-quality-gate.md) | `loop.py` (`SingleAgentLoop.run`, `Maker.propose`) | None (no automated test) | Implemented |
| FR-06 | Each failed strategy is recorded as a rule in RULES.md. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-learned-rules-in-rules-md.md) | `loop.py` (`append_rule`) | None (no automated test) | Implemented |
| FR-07 | Strategies recorded as failed are not tried again on later runs. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-learned-rules-in-rules-md.md) | `loop.py` (`SingleAgentLoop.__init__`, `learned_rules`, `Maker.propose`) | None (no automated test) | Implemented |
| FR-08 | A passing fix is written to a proposal file, and the target file is not changed. | README.md, VISION.md | [§1](../architecture/01-introduction-and-goals.md), [ADR-0006](../adr/0006-propose-never-merge.md) | `loop.py` (`SingleAgentLoop._open_pr`) | None (no automated test) | Implemented |
| FR-09 | The gate checks parse, then lint, then the full test suite. | VISION.md, README.md | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-deterministic-quality-gate.md) | `loop.py` (`Checker.gate`) | None (no automated test) | Implemented |
| FR-10 | Each attempt runs in a throwaway copy of the target files. | README.md, VISION.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-throwaway-copy-per-attempt.md) | `loop.py` (`SingleAgentLoop._worktree`) | None (no automated test) | Implemented |
| FR-11 | Progress and results are printed and appended to a notifications log. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `loop.py` (`notify`) | None (no automated test) | Implemented |
| FR-12 | A scheduler can start the loop through a script. | README.md | [§7](../architecture/07-deployment-view.md) | `run_loop.sh` | None (no automated test) | Partial |
| FR-13 | The maker reads VISION.md and SKILL.md on every run. | README.md (section 3c) | [§8](../architecture/08-crosscutting-concepts.md) | `loop.py` (`Maker.__init__`) | None (no automated test) | Partial |
| FR-14 | A fleet of research, engineering and QA agents runs under an orchestrator. | README.md (section 4) | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `fleet.py` (`FleetOrchestrator`) | None (no automated test) | Partial |

Notes on the Partial and Not implemented rows:
- **FR-12**: `run_loop.sh` runs the loop. The schedule exists only as a cron example in a comment. No schedule file is in the repo.
- **FR-13**: the maker loads both files into attributes, but `propose` never reads them.
- **FR-14**: the orchestrator only prints three messages. Engineering and QA are created but never called.

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | A run needs no network access and no API key. | README.md | [§10](../architecture/10-quality-requirements.md), [ADR-0002](../adr/0002-plain-python-stdlib-no-manifest.md) | `loop.py` (`Maker`, a fixed list), no network calls in the code | None (no automated test) | Implemented |
| NFR-02 | Each run stops after `MAX_ATTEMPTS` attempts. | Inferred from code | [§11](../architecture/11-risks-and-technical-debt.md) (R1) | `loop.py` (`MAX_ATTEMPTS`, `SingleAgentLoop.run`) | None (no automated test) | Partial |
| NFR-03 | A failed attempt leaves no files behind in the repo. | Inferred from code | [§10](../architecture/10-quality-requirements.md), [ADR-0004](../adr/0004-throwaway-copy-per-attempt.md) | `loop.py` (`SingleAgentLoop._worktree`, `finally` block in `SingleAgentLoop.run`) | None (no automated test) | Implemented |

NFR-02 is partial. With four candidates, the fifth attempt raises `RuntimeError` in `Maker.propose`, so the loop ends by exception and never sends its give-up notice.

## Coverage summary
- Requirements: 17 in total (14 FR, 3 NFR).
- With automated tests: 4 (FR-01 to FR-04). All four are tests of `slugify()` in `target/test_string_utils.py`. None is a test of the loop itself.
- Status: 7 Implemented FR (FR-05 to FR-11) and 2 Implemented NFR (NFR-01, NFR-03), 9 in total. 6 Partial (FR-01, FR-02, FR-12, FR-13, FR-14, NFR-02). 2 Not implemented (FR-03, FR-04). 0 Unverified.
- By reading the code, five of the six tests in `target/test_string_utils.py` fail on the committed stub. Only test_basic should pass. This was not run.

## Gaps

### Requirements without automated tests
- Everything except FR-01 to FR-04 (13 requirements): no test covers the loop, the gate, the memory, the proposal, the worktree, the notifications, the fleet or the runner script.

### Documented features missing from the code
- FR-03 and FR-04: the `slugify()` rules are not in `target/string_utils.py`. The fix is a candidate in `loop.py`, but no run writes it into the target. This is intentional for the demo.
- FR-01 and FR-02: the target stub only partly meets these rules.
- FR-12: the cron schedule is not in the repo.
- FR-13: the maker does not use `VISION.md` or `SKILL.md`.
- FR-14: the fleet does not run engineering or QA work.
- NFR-02: the give-up path is not reachable with the current four candidates.
