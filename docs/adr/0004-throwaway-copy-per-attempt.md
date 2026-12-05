# ADR-0004: Each attempt runs in a throwaway copy of the target

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no repo file records it.

## Context
Each attempt writes a candidate string_utils.py and runs the test suite against it. VISION.md says a wrong attempt should be cheap because the work happens on a throwaway copy. README.md calls this a "worktree", but the code does not use git. `SingleAgentLoop._worktree()` creates a temporary directory with `tempfile.mkdtemp`, copies the .py files from the target folder into it, and `run()` deletes it in a `finally` block.

## Decision
Each attempt runs in a new temporary directory that holds copies of the .py files from the target folder. The directory is removed after the attempt, even when the attempt raises an error.

## Alternatives Considered
### Alternative 1: A git worktree per attempt
- **Pros**: Matches the name used in the README.
- **Cons**: Needs git and a clean repo state at run time.
- **Why not**: (inferred) The code calls no external tools for this step, and the name "worktree" in the README is a loose description.

### Alternative 2: Edit the target in place and revert on failure
- **Pros**: No copy step.
- **Cons**: A crash between the edit and the revert leaves the target changed.
- **Why not**: (inferred) It conflicts with the goal that a run never changes the target.

## Consequences
### Positive
- The target file is never changed by an attempt.
- Each attempt starts from a clean copy, so one attempt cannot affect the next.

### Negative
- Only `*.py` files are copied. A non-Python file added to `target/` is invisible to the gate.

### Risks
- None significant for a small repo. Temporary directories are created under the system temp folder and removed after each attempt.
