# 10. Quality requirements

This section lists the quality scenarios that the code shows. Each one names the related requirement in the [RTM](../05-rtm/README.md). No scenario has a measured target, and none has an automated test.

**Evidence:** `loop.py` (`SingleAgentLoop._open_pr`, `SingleAgentLoop.run`, `Checker.gate`, `Maker`), `target/test_string_utils.py`

## Quality tree

```mermaid
flowchart LR
    Q["Quality"] --> Rel["Reliability"]
    Q --> FS["Functional suitability"]
    Q --> Port["Portability"]
    Rel --> QS1["QS-01 target unchanged after a pass"]
    Rel --> QS5["QS-05 no copy left after an attempt"]
    FS --> QS2["QS-02 failing candidate never proposed"]
    FS --> QS3["QS-03 recorded dead end not retried"]
    Port --> QS4["QS-04 no network or API key needed"]
```

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement |
|----|---------|---------------------------------------|---------|---------------------|
| QS-01 | Reliability | Source: a run. Stimulus: a candidate passes the gate. Response: `target/string_utils.py` keeps its content, and the fix is written to the proposal file in the runtime folder. | Target not defined | [FR-08](../05-rtm/README.md#functional-requirements) |
| QS-02 | Functional suitability | Source: a candidate. Stimulus: it fails parse, lint or the test suite. Response: it is never proposed, and the reason is recorded. | Target not defined | [FR-09](../05-rtm/README.md#functional-requirements) |
| QS-03 | Functional suitability | Source: a later run. Stimulus: a strategy is recorded as failed in `RULES.md`. Response: the maker does not propose it again. | Target not defined | [FR-07](../05-rtm/README.md#functional-requirements) |
| QS-04 | Portability | Source: a run on a machine with Python 3. Stimulus: start of the run. Response: no network access and no API key are used. | Target not defined | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Reliability | Source: an attempt. Stimulus: the attempt ends, with or without an error. Response: its temporary copy is removed. | Target not defined | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
