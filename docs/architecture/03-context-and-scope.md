# 3. Context and scope

## Business context
The repo is a learning demo. It shows a closed loop with a fixed goal, an automatic check and a human who merges. It is not a product, and it has no users beyond its maintainer and its readers.

| Partner | Input to the system | Output from the system |
|---|---|---|
| Maintainer | Runs `python3 loop.py`, `fleet.py` or `run_loop.sh`. Edits `RULES.md`, `VISION.md` and `SKILL.md`. | Notifications and a proposal file. Reviews and merges the fix by hand. |
| Scheduler (external, example only) | Calls `run_loop.sh` at the time set in its cron entry. | Runs the loop. |

## Technical context
| Channel | Direction | Notes |
|---|---|---|
| Python 3 interpreter | Runs `loop.py` and `fleet.py` | No network use in the code. |
| pytest (external tool) | Run as a subprocess by the gate | Runs against a temporary copy of the target. |
| `RULES.md` | Read and appended by the loop | Plain text, below a marker line. |
| `target/` | Read by the loop, copied to a temporary folder | `string_utils.py` and `test_string_utils.py`. |
| Notifications log | Appended by the loop | A file in a runtime folder named .loop, created at run time. |
| Proposal file | Written by the loop when a candidate passes | Also in the runtime folder. The target file is not changed. |

```mermaid
flowchart LR
    Maintainer["Maintainer"] -->|"runs loop.py or fleet.py"| Loop["Sleep_Loop scripts"]
    Cron["Cron scheduler external"] -->|"calls run_loop.sh"| Loop
    Loop -->|"reads and appends"| Rules["RULES.md"]
    Loop -->|"copies files to temp folder"| Target["target folder"]
    Loop -->|"runs pytest on the copy"| Pytest["pytest external tool"]
    Loop -->|"appends lines"| Log["notifications log"]
    Loop -->|"writes proposal"| Proposal["proposal file"]
    Maintainer -->|"merges by hand"| Target
```
