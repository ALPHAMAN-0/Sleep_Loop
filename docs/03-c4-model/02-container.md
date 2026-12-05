# C4 Level 2: Container, Sleep_Loop

This diagram zooms into the Sleep_Loop box. It shows the runnable parts, the files they read and write, and the external systems. It is for technical readers.

```mermaid
flowchart TB
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Starts runs and reviews proposals"])
    cron["<b>Cron Scheduler</b><br/>[External System]<br/>Optional schedule (example only)"]
    pytest["<b>pytest</b><br/>[External System]<br/>Runs the test suite"]
    subgraph boundary ["Sleep_Loop [Software System]"]
        auto["<b>Automation Script</b><br/>[Container: Bash run_loop.sh]<br/>Changes to its own folder and runs loop.py"]
        loop["<b>Loop Script</b><br/>[Container: Python 3 loop.py]<br/>Runs attempts, gates candidates, records dead ends"]
        fleet["<b>Fleet Sketch</b><br/>[Container: Python 3 fleet.py]<br/>Prints a three-step fleet outline; fixes nothing"]
        target[("<b>Target Code</b><br/>[Container: Python files]<br/>Broken slugify() and its six tests")]
        rules[("<b>Rules Memory</b><br/>[Container: Markdown file RULES.md]<br/>Seeded and learned rules")]
        knowledge[("<b>Project Knowledge</b><br/>[Container: Markdown files]<br/>VISION.md and SKILL.md, read by the maker")]
        runtime[("<b>Runtime Folder</b><br/>[Container: local folder .loop]<br/>Notifications log and proposed fix")]
        work["<b>Attempt Workspace</b><br/>[Container: temporary folder]<br/>Copy of the target files for one attempt"]
    end

    maintainer -->|"Runs<br/>[shell]"| loop
    maintainer -->|"Runs<br/>[shell]"| auto
    cron -->|"Runs<br/>[shell] (inferred)"| auto
    auto -->|"Runs python3 loop.py<br/>[shell]"| loop
    fleet -->|"Imports Maker, Checker and notify from<br/>[Python import]"| loop
    loop -->|"Reads at start-up<br/>[file I/O]"| knowledge
    loop -->|"Reads and appends learned rules<br/>[file I/O]"| rules
    loop -->|"Reads the target code to copy it<br/>[file I/O]"| target
    loop -->|"Writes each candidate and runs the gate in<br/>[file I/O]"| work
    loop -->|"Runs the test suite in<br/>[subprocess]"| pytest
    loop -->|"Appends notifications and writes the proposal to<br/>[file I/O]"| runtime

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class maintainer c4person
    class auto,loop,fleet,target,rules,knowledge,runtime,work c4container
    class cron,pytest c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Maintainer | Person | Not applicable | Starts runs and reviews the proposal |
| Cron Scheduler | External System | cron (inferred) | Optional schedule. Only an example comment exists in `run_loop.sh` |
| pytest | External System | Python package | Runs the test suite for each candidate |
| Automation Script | Container | Bash (`run_loop.sh`) | Changes to its own folder and runs `loop.py` |
| Loop Script | Container | Python 3 (`loop.py`) | Runs the attempt loop, the maker, the gate, memory and notifications |
| Fleet Sketch | Container | Python 3 (`fleet.py`) | Outlines a multi-agent shape. Its orchestrator only sends three messages |
| Target Code | Container | Python files (`target/`) | The broken `slugify()` and its tests. Changed only by a person |
| Rules Memory | Container | Markdown (`RULES.md`) | Human-written rules above a marker, learned rules below it |
| Project Knowledge | Container | Markdown (`VISION.md`, `SKILL.md`) | The goal and project facts the maker loads at start-up |
| Runtime Folder | Container | Local folder `.loop` (gitignored) | Notifications log and the proposed fix |
| Attempt Workspace | Container | Temporary folder | Copy of the target `*.py` files for one attempt, removed afterwards |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Maintainer | Loop Script | Runs the loop | Shell |
| Maintainer | Automation Script | Runs the loop through the script | Shell |
| Cron Scheduler | Automation Script | Runs the script on a schedule (inferred) | Shell |
| Automation Script | Loop Script | Runs `python3 loop.py` | Shell |
| Fleet Sketch | Loop Script | Imports the maker, the checker and the notifier | Python import |
| Loop Script | Project Knowledge | Reads the goal and skill files at start-up | File read |
| Loop Script | Rules Memory | Reads learned rules and appends a rule per failure | File read and append |
| Loop Script | Target Code | Reads the `*.py` files to copy them | File read |
| Loop Script | Attempt Workspace | Writes the candidate and runs the gate there | File write |
| Loop Script | pytest | Runs the test suite in the workspace | Subprocess |
| Loop Script | Runtime Folder | Appends notifications and writes the proposal | File write |

**Evidence:** `loop.py`, `fleet.py`, `run_loop.sh`, `RULES.md`, `VISION.md`, `SKILL.md`, `target/`, `.gitignore`
