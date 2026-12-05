# Architecture (arc42)

Sleep_Loop is a Python demo of a closed, self-learning loop. The loop repairs a deliberately broken `slugify()` function in `target/string_utils.py`, records each failed attempt as a rule in `RULES.md`, and writes a passing fix to a proposal file in `.loop/`. It never merges. The code is two Python scripts (`loop.py`, `fleet.py`), a Bash entry script (`run_loop.sh`), and a target module with its tests.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The demo, its key features, four quality goals and three stakeholder roles. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Standard library only, no manifest, pytest assumed, and the fixed `slugify()` signature. |
| 3 | [Context and scope](03-context-and-scope.md) | The maintainer, the optional cron scheduler and pytest, with the files the loop reads and writes. |
| 4 | [Solution strategy](04-solution-strategy.md) | A deterministic ladder of fixes, a deterministic gate, a copy per attempt, and rules in a file. |
| 5 | [Building block view](05-building-block-view.md) | The scripts, the target, the memory files and the classes inside `loop.py`. |
| 6 | [Runtime view](06-runtime-view.md) | Three scenarios: a run that learns and passes, a later run that skips dead ends, and a run that runs out of candidates. |
| 7 | [Deployment view](07-deployment-view.md) | Three commands to run, the Python and pytest needs, and a schedule that lives outside the repo. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Plain-text persistence, notifications through a log, the gate, isolation and testing. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The six ADRs: the record format and five design decisions. |
| 10 | [Quality requirements](10-quality-requirements.md) | Five quality scenarios with their related requirements. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Missing give-up path, misleading pytest message, undeclared pytest, and unused fleet code. |
| 12 | [Glossary](12-glossary.md) | The loop's vocabulary: attempt, candidate, gate, dead end, proposal and marker line. |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md). For the diagrams, see the [C4 model](../03-c4-model/README.md). For the requirements, see the [RTM](../05-rtm/README.md).
