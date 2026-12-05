# C4 Level 1: System Context, Sleep_Loop

This diagram shows Sleep_Loop as one box, the maintainer who runs it, and the external systems it touches. It is for everyone.

```mermaid
flowchart TB
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Runs the loop, reads the proposal and merges the fix by hand"])
    loop["<b>Sleep_Loop</b><br/>[Software System]<br/>Repairs the broken slugify() function and learns from failed attempts"]
    cron["<b>Cron Scheduler</b><br/>[External System]<br/>Would start the loop on a schedule (example in a comment only)"]
    pytest["<b>pytest</b><br/>[External System]<br/>Runs the test suite against each candidate"]

    maintainer -->|"Starts the loop and reads the proposal using<br/>[Python 3, local files]"| loop
    cron -->|"Starts the loop using<br/>[shell] (inferred)"| loop
    loop -->|"Runs the test suite on each candidate using<br/>[subprocess]"| pytest

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class maintainer c4person
    class loop c4system
    class cron,pytest c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Maintainer | Person | Not applicable | Runs the loop, reviews the proposed fix and copies it into `target/` by hand |
| Sleep_Loop | Software System | Python 3, Bash | Runs repair attempts on `slugify()`, gates each candidate, and records failures as rules |
| Cron Scheduler | External System | cron (inferred) | Would run `run_loop.sh` on a schedule. The repo has only a cron example in a comment |
| pytest | External System | Python package (not declared in the repo) | Runs the six tests in `target/test_string_utils.py` for each candidate |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Maintainer | Sleep_Loop | Runs `loop.py`, `fleet.py` or `run_loop.sh`, and reads the notifications and the proposal | Local shell and files |
| Cron Scheduler | Sleep_Loop | Starts `run_loop.sh` at the time set in its entry (inferred) | Shell |
| Sleep_Loop | pytest | Runs the suite on each candidate in a temporary copy | Subprocess (`sys.executable -m pytest`) |

The maintainer also copies an accepted fix into `target/string_utils.py` by hand. The loop never does this (see [ADR-0006](../04-adr/0006-propose-never-merge.md)).

**Evidence:** `README.md`, `run_loop.sh`, `loop.py` (`Checker.gate`), `fleet.py`
