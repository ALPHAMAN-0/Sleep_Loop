# C4 Level 3: Component, Loop Script

This diagram zooms into the Loop Script container (`loop.py`). It is for developers. Other containers have no component diagram: the Automation Script is one command, the Target Code is one function with a test file, and the Fleet Sketch is a stub (its classes are listed in [arc42 section 5](../02-arc42/05-building-block-view.md)).

## Loop Script

```mermaid
flowchart TB
    subgraph loopBoundary ["Loop Script [Container: Python 3]"]
        run["<b>SingleAgentLoop</b><br/>[Component: Python class]<br/>Runs up to MAX_ATTEMPTS attempts and stops at the first pass"]
        maker["<b>Maker</b><br/>[Component: Python class]<br/>Returns the next untried candidate fix from a fixed list"]
        checker["<b>Checker</b><br/>[Component: Python class]<br/>Runs the gate: parse, lint and pytest"]
        memory["<b>Memory Functions</b><br/>[Component: Python functions]<br/>learned_rules and append_rule read and write the rules"]
        notifier["<b>Notifier</b><br/>[Component: Python function]<br/>notify prints a line and appends it to the log"]
    end
    rules[("<b>Rules Memory</b><br/>[Container: RULES.md]")]
    knowledge[("<b>Project Knowledge</b><br/>[Container: VISION.md, SKILL.md]")]
    work["<b>Attempt Workspace</b><br/>[Container: temporary folder]"]
    runtime[("<b>Runtime Folder</b><br/>[Container: .loop]")]
    pytest["<b>pytest</b><br/>[External System]"]

    run -->|"Asks for the next candidate using<br/>[method call]"| maker
    run -->|"Gates the candidate using<br/>[method call]"| checker
    run -->|"Records a failed strategy using<br/>[function call]"| memory
    run -->|"Reports progress using<br/>[function call]"| notifier
    run -->|"Copies target files into<br/>[file copy]"| work
    maker -->|"Reads at start-up<br/>[file read]"| knowledge
    maker -->|"Reads learned rules on each proposal<br/>[function call]"| memory
    checker -->|"Runs pytest in the workspace using<br/>[subprocess]"| pytest
    checker -->|"Reads the candidate file from<br/>[file read]"| work
    memory -->|"Reads and appends<br/>[file I/O]"| rules
    notifier -->|"Appends lines to<br/>[file I/O]"| runtime
    run -->|"Writes the proposal when a candidate passes<br/>[file write]"| runtime

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class rules,knowledge,work,runtime c4container
    class run,maker,checker,memory,notifier c4component
    class pytest c4external
    style loopBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| SingleAgentLoop | Component | Python class | Runs the attempts: copy, propose, gate, then learn or stop |
| Maker | Component | Python class | Returns the first candidate whose name is not in the failed set. Raises `RuntimeError` when none is left |
| Checker | Component | Python class | Runs parse, lint and pytest on a candidate and returns `(ok, reason)` |
| Memory Functions | Component | Python functions | `learned_rules` reads the rules below the marker; `append_rule` adds one |
| Notifier | Component | Python function | `notify` prints a line and appends it to the notifications log |
| Rules Memory | Container | Markdown (`RULES.md`) | Stores the rules |
| Project Knowledge | Container | Markdown (`VISION.md`, `SKILL.md`) | Read by `Maker.__init__`. The maker does not use the text (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R5) |
| Attempt Workspace | Container | Temporary folder | One copy of the target per attempt |
| Runtime Folder | Container | Folder `.loop` | Notifications log and proposal |
| pytest | External System | Python package | Runs the test suite |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| SingleAgentLoop | Maker | Asks for the next candidate | Method call |
| SingleAgentLoop | Checker | Gates the candidate | Method call |
| SingleAgentLoop | Memory Functions | Records a failed strategy; reads dead ends at start-up | Function call |
| SingleAgentLoop | Notifier | Reports each step | Function call |
| SingleAgentLoop | Attempt Workspace | Copies the target files | File copy |
| SingleAgentLoop | Runtime Folder | Writes the proposal when a candidate passes | File write |
| Maker | Project Knowledge | Reads the goal and skill files at start-up | File read |
| Maker | Memory Functions | Reads the learned rules for each proposal | Function call |
| Checker | Attempt Workspace | Reads the candidate file for the lint checks | File read |
| Checker | pytest | Runs the test suite in the workspace | Subprocess |
| Memory Functions | Rules Memory | Reads and appends rules | File I/O |
| Notifier | Runtime Folder | Appends lines to the notifications log | File I/O |

**Evidence:** `loop.py` (`Maker`, `Checker`, `SingleAgentLoop`, `learned_rules`, `append_rule`, `notify`)

## Fleet Sketch

No component diagram for the Fleet Sketch: `fleet.py` has three small classes under one orchestrator, and the orchestrator only prints three messages. The classes are listed in [arc42 section 5](../02-arc42/05-building-block-view.md).
