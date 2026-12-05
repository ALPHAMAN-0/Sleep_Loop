# 3. Context and scope

Sleep_Loop is a learning demo, not a product. It shows a closed loop with a fixed goal, an automatic check and a person who decides about the merge. Its only users are its maintainer and its readers.

**Evidence:** `README.md`, `loop.py`, `run_loop.sh`, `RULES.md`

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|---|---|---|
| Maintainer | Runs `python3 loop.py`, `python3 fleet.py` or `./run_loop.sh`. Edits `RULES.md`, `VISION.md` and `SKILL.md`. | A notifications log and a proposal file. The maintainer reviews the fix and merges it by hand. |
| Cron scheduler (external, example only) | Would call `run_loop.sh` at the time set in its entry. | Runs the loop. |

## Technical context

| Interface | Protocol / format | Channel and notes |
|---|---|---|
| Python 3 interpreter | Runs `loop.py` and `fleet.py` | The code makes no network calls. |
| pytest (external tool) | Subprocess; exit code and stdout | The gate runs `-m pytest -q --no-header -x` in the attempt workspace. |
| `RULES.md` | Markdown bullets, file read and append | Read at start-up. A line is appended after each failed attempt. |
| `target/` | Python files, file copy | The `*.py` files are copied to a temporary folder for each attempt. |
| Notifications log | Text lines with a time stamp | Written in the runtime folder `.loop` by `notify`. |
| Proposal file | Python file | Written in the runtime folder `.loop` when a candidate passes. The target file is not changed. |
| `VISION.md`, `SKILL.md` | Markdown, file read | Read by `Maker.__init__` at start-up. |

The loop uses no endpoints and no environment variables.

## Scope

- Inside the system: the attempt loop, the maker, the gate, the rules memory, the notifications, the fleet sketch, the target stub and its tests.
- Outside the system: merging a fix (the maintainer), scheduling (set outside the repository), running the tests (pytest), and any model or API (none is used).

The C4 view of this context is [C4 Level 1: System Context](../03-c4-model/01-system-context.md).
