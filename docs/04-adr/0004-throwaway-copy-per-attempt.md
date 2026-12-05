---
status: accepted
date: 2026-07-17
decision-makers: project maintainers
---

# Each attempt runs in a throwaway copy of the target

## Context and Problem Statement

Each attempt writes a candidate `string_utils.py` and runs the test suite against it. A wrong attempt must cost nothing, and an attempt must never change the real target. Where does an attempt do its work?

## Decision Drivers

* The target file must never change during an attempt.
* One attempt must not affect the next.
* A crash must not leave partial changes behind.

## Considered Options

* A new temporary folder with copies of the target files, per attempt
* A git worktree per attempt
* Editing the target in place and reverting on failure

## Decision Outcome

Chosen option: "A new temporary folder with copies of the target files, per attempt", because it keeps the target untouched and needs no external tool.

### Consequences

* Good, because the target file is never changed by an attempt.
* Good, because each attempt starts from a clean copy, so one attempt cannot affect the next.
* Bad, because only `*.py` files are copied. A non-Python file added to `target/` is invisible to the gate.

### Confirmation

`SingleAgentLoop._worktree` copies `TARGET.glob("*.py")` into a folder made by `tempfile.mkdtemp`. `SingleAgentLoop.run` removes that folder in a `finally` block, so the removal also happens when an attempt raises an error.

## Pros and Cons of the Options

### A git worktree per attempt

* Good, because it matches the name "worktree" used in the README.
* Bad, because it needs git and a clean repository state at run time (inferred).

### Editing the target in place and reverting on failure

* Good, because there is no copy step.
* Bad, because a crash between the edit and the revert leaves the target changed. It conflicts with the goal that a run never changes the target (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `loop.py` (`SingleAgentLoop._worktree`, `SingleAgentLoop.run`), `VISION.md`, `README.md`. The README calls the copy a "worktree", but the code does not use git. The first git evidence is commit `7ce489b` (2026-07-17). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: none significant for a small repository. The copies are created in the system temporary folder and removed after each attempt.
