# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    Automation["run_loop.sh automation entry"] --> Loop["loop.py single agent loop"]
    Loop --> Maker["Maker candidate ladder"]
    Loop --> Checker["Checker gate"]
    Loop --> Memory["RULES.md memory"]
    Loop --> Target["target folder"]
    Loop --> Output["proposal and notifications in the runtime folder"]
    Vision["VISION.md and SKILL.md"] --> Maker
    Fleet["fleet.py sketch"] --> Maker
    Fleet --> Checker
```

| Block | Responsibility | Source path |
|---|---|---|
| Automation entry | Runs `loop.py`. The cron example is in a comment only. | `run_loop.sh` |
| Single agent loop | Runs attempts, calls the gate, records failures, writes the proposal. | `loop.py` (`SingleAgentLoop`) |
| Maker | Returns the next untried candidate fix. | `loop.py` (`Maker`) |
| Checker | Runs the gate: parse, lint, pytest. | `loop.py` (`Checker`) |
| Memory | Reads and appends learned rules. | `RULES.md`, `loop.py` (`learned_rules`, `append_rule`) |
| Notifications | Prints a line and appends it to the log. | `loop.py` (`notify`) |
| Target code | The broken `slugify()` and its six tests. | `target/string_utils.py`, `target/test_string_utils.py` |
| Goal and project knowledge | The goal and the rules for the function. Read by the maker at start-up. | `VISION.md`, `SKILL.md` |
| Fleet sketch | Three specialist classes under an orchestrator. Only logs messages. | `fleet.py` |

The runtime output (the notifications log and the proposal file) is written into a folder named .loop. The folder is gitignored and does not exist in the repo.

## Level 2: `loop.py`

```mermaid
flowchart TD
    Init["SingleAgentLoop init"] --> Recover["learned_rules recovers dead ends"]
    Run["SingleAgentLoop run"] --> Work["_worktree copies target files"]
    Run --> Propose["Maker propose"]
    Propose --> Gate["Checker gate"]
    Gate -->|"fails"| Learn["append_rule"]
    Gate -->|"passes"| Open["_open_pr writes proposal"]
    Learn --> Notify["notify"]
    Open --> Notify
```

| Class or function | Responsibility |
|---|---|
| `SingleAgentLoop.__init__` | Builds the maker and checker. Recovers failed strategy names from `RULES.md`. |
| `SingleAgentLoop.run` | The attempt loop. Creates a copy, proposes, gates, learns, and cleans up. |
| `SingleAgentLoop._worktree` | Creates a temporary folder with copies of the .py files in the target folder. |
| `SingleAgentLoop._open_pr` | Writes the passing candidate to the proposal file and notifies. It does not open a pull request. |
| `Maker.propose` | Returns the first candidate whose name is not in the failed set. |
| `Checker.gate` | Returns `(ok, reason)` from the three checks. |
| `learned_rules`, `append_rule`, `notify` | Memory read, memory write, and notification. |

## `fleet.py`
`FleetOrchestrator.run()` calls `notify()` three times and returns. `ResearchAgent.work()` returns a fixed contract string. `EngineeringAgent` and `QAAgent` are created but never called. See [§11](11-risks-and-technical-debt.md).
