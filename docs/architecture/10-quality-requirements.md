# 10. Quality requirements

## Quality tree
```mermaid
flowchart TD
    Q["Quality"] --> S["Safety"]
    Q --> V["Verifiability"]
    Q --> L["Learning"]
    Q --> R["Repeatability"]
    S --> QS1["QS-01 target unchanged after a pass"]
    S --> QS2["QS-05 no files left after an attempt"]
    V --> QS3["QS-02 failing candidate never proposed"]
    L --> QS4["QS-03 recorded dead end not retried"]
    R --> QS5["QS-04 no network or API key needed"]
```

## Quality scenarios
| ID | Quality | Scenario | Evidence in code | Automated test |
|----|---------|----------|------------------|----------------|
| QS-01 | Safety | After a run that passes, `target/string_utils.py` has the same content as before the run. | `_open_pr` writes only the proposal file. Attempts use copies. | None |
| QS-02 | Verifiability | A candidate that fails parse, lint or the test suite is never proposed. | `Checker.gate` returns before `_open_pr` on any failure. | None |
| QS-03 | Learning | A strategy that a previous run recorded as failed is not tried again. | `SingleAgentLoop.__init__` and `Maker.propose`. | None |
| QS-04 | Repeatability | A run needs no network access and no API key. | `Maker` is a fixed list. The code makes no network calls. | None |
| QS-05 | Safety | After each attempt, the temporary copy is deleted, even on error. | `finally` block in `SingleAgentLoop.run`. | None |

These scenarios are stated from the code. None of them has an automated test in the repo.
