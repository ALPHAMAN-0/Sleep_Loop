# 6. Runtime view

## Scenario 1: a run that fails, learns and then passes

```mermaid
sequenceDiagram
    participant U as Scheduler or user
    participant L as loop.py
    participant R as RULES.md
    participant T as Temp copy
    participant C as Checker
    U->>L: run loop.py
    L->>R: read learned rules
    loop Each attempt up to 8
        L->>T: copy target py files
        L->>L: Maker proposes next untried candidate
        L->>C: gate the candidate in the temp copy
        C-->>L: result and reason
        alt Gate fails
            L->>R: append rule for the strategy
        else Gate passes
            L->>L: write proposal and stop the loop
        end
        L->>T: delete temp copy
    end
```

The README reports that the first run failed three strategies and passed on attempt 4. The rules that record those failures are in [RULES.md](../../RULES.md).

## Scenario 2: a later run skips recorded dead ends

```mermaid
sequenceDiagram
    participant U as Scheduler or user
    participant L as loop.py
    participant R as RULES.md
    U->>L: run loop.py
    L->>R: read learned rules
    R-->>L: strategy names marked as failed
    L->>L: skip strategies already recorded as failed
    L->>L: Maker proposes the next untried candidate
    Note over L: the gate and the proposal then run as in scenario 1
```

## Scenario 3: all candidates have failed

```mermaid
sequenceDiagram
    participant U as Scheduler or user
    participant L as loop.py
    participant M as Maker
    U->>L: run loop.py
    loop Each attempt
        L->>M: propose next untried candidate
        M-->>L: candidate, or RuntimeError when none are left
    end
    Note over L: the RuntimeError is not caught in run, so the give up notice is never sent
```

This scenario is read from the code and was not run. See [§11](11-risks-and-technical-debt.md).
