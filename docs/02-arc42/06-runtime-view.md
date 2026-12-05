# 6. Runtime view

This section shows the three scenarios that matter most: a run that fails and then passes, a later run that skips recorded dead ends, and a run where every candidate has failed. The participants use the names of the [C4 model](../03-c4-model/03-component.md).

**Evidence:** `loop.py` (`SingleAgentLoop.run`, `Maker.propose`, `Checker.gate`), `RULES.md`, `README.md`

## Scenario 1: a run that fails, learns and then passes

```mermaid
sequenceDiagram
    participant U as Maintainer
    participant L as Loop Script
    participant R as Rules Memory
    participant W as Attempt Workspace
    participant C as Checker
    U->>L: runs loop.py
    L->>R: reads learned rules
    loop Each attempt, up to MAX_ATTEMPTS
        L->>W: copies target files
        L->>L: Maker proposes the next untried candidate
        L->>C: gates the candidate in the workspace
        C-->>L: (ok, reason)
        alt Gate fails
            L->>R: appends a rule for the strategy
        else Gate passes
            L->>L: writes the proposal and stops
        end
        L->>W: removes the workspace
    end
```

The README reports that the first run failed three strategies, turned each into a rule, and passed on attempt 4. The rules that record those failures are in [RULES.md](../../RULES.md).

## Scenario 2: a later run skips recorded dead ends

```mermaid
sequenceDiagram
    participant U as Maintainer
    participant L as Loop Script
    participant R as Rules Memory
    U->>L: runs loop.py
    L->>R: reads learned rules
    R-->>L: strategy names recorded as failed
    L->>L: skips the strategies already recorded as failed
    L->>L: Maker proposes the next untried candidate
    Note over L: the gate and the proposal then run as in scenario 1
```

The README reports that the second run recovered those three dead ends and passed on attempt 1.

## Scenario 3: every candidate has failed

```mermaid
sequenceDiagram
    participant U as Maintainer
    participant L as Loop Script
    participant M as Maker
    U->>L: runs loop.py
    loop Each attempt
        L->>M: proposes the next untried candidate
        M-->>L: candidate, or RuntimeError when none is left
    end
    Note over L: the RuntimeError is not caught in run, so the give-up notice is never sent
```

`Maker.propose` raises `RuntimeError` once all four candidate names are in the failed set. That set can be full at the start of a run (when `RULES.md` records all four names) or after four failed attempts in the same run, so the fifth attempt raises. `SingleAgentLoop.run` does not catch the error, so the "loop gave up" notice is not sent. This scenario was read from the code and was not run. See [section 11](11-risks-and-technical-debt.md), R1.
