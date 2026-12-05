# 5. Building block view

This section shows the main parts of the repository and what each one is for.

**Evidence:** `loop.py`, `fleet.py`, `run_loop.sh`, `RULES.md`, `VISION.md`, `SKILL.md`, `target/`

## Level 1: whole system

The whitebox of the whole system is in [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|---|---|---|
| Automation Script | Changes to its own folder and runs `loop.py`. The cron example is in a comment only. | `run_loop.sh` |
| Loop Script | Runs the attempt loop, the maker, the gate, the memory and the notifications. | `loop.py` |
| Fleet Sketch | Imports the maker, checker and notifier. Its orchestrator only sends three messages. | `fleet.py` |
| Target Code | The broken `slugify()` and its six tests. Changed only by a person. | `target/string_utils.py`, `target/test_string_utils.py` |
| Rules Memory | Human-written rules above a marker, and learned rules below it. | `RULES.md` |
| Project Knowledge | The goal and the project facts that the maker loads at start-up. | `VISION.md`, `SKILL.md` |
| Runtime Folder | Notifications log and proposed fix. The folder is gitignored and created at run time. | `loop.py` (`NOTIFY_LOG`, `PATCH_OUT`), `.gitignore` |
| Attempt Workspace | A temporary copy of the target files for one attempt, removed afterwards. | `loop.py` (`SingleAgentLoop._worktree`) |

## Loop Script

The whitebox of the Loop Script is in [C4 Level 3: Component](../03-c4-model/03-component.md#loop-script).

| Class or function | Responsibility | Source path |
|---|---|---|
| `SingleAgentLoop` | Runs up to `MAX_ATTEMPTS` attempts: copy, propose, gate, learn or stop. Recovers dead ends in `__init__`. | `loop.py` |
| `SingleAgentLoop._worktree` | Creates the temporary folder and copies the `*.py` files of the target. | `loop.py` |
| `SingleAgentLoop._open_pr` | Writes the passing candidate to the proposal file and notifies. It does not open a pull request. | `loop.py` |
| `Maker` | Returns the first candidate whose name is not in the failed set. Raises `RuntimeError` when none is left. | `loop.py` |
| `Checker` | Runs the gate (`Checker.gate`): parse, lint and pytest. Returns `(ok, reason)`. | `loop.py` |
| `learned_rules`, `append_rule` | Read and write the learned rules in `RULES.md`. | `loop.py`, `RULES.md` |
| `notify` | Prints a line and appends it to the notifications log. | `loop.py` |

### Important interfaces

- `Maker.propose(failed)` returns `(name, code)`, and `Checker.gate(workdir)` returns `(ok, reason)`. The loop depends on both shapes.
- A text contract links `append_rule` and `SingleAgentLoop.__init__`: the rule text must contain `strategy '<name>' fails`. The regular expression depends on it.
- `fleet.py` imports `Maker`, `Checker` and `notify` from `loop.py`.

## Fleet Sketch

`FleetOrchestrator.run()` calls `notify()` three times and returns. `ResearchAgent.work()` returns a fixed contract string. `EngineeringAgent` and `QAAgent` are created but never called. See [section 11](11-risks-and-technical-debt.md), R8.
