# ADR-0006: The loop proposes fixes and never merges them

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no repo file records it.

## Context
`run_loop.sh` is meant to run on a schedule, without a person present. A change to the target code made without review would ship unseen. README.md says "The merge is yours", and VISION.md says the loop works on a throwaway copy. When a candidate passes, `SingleAgentLoop._open_pr()` writes the code to a proposal file in the runtime folder and calls `notify()`. It does not touch `target/string_utils.py`.

## Decision
A passing run writes the candidate to a proposal file and prints a notification. The loop never edits `target/string_utils.py` and never merges anything.

## Alternatives Considered
### Alternative 1: Write the fix into the target and commit it
- **Pros**: The fix is applied without a person.
- **Cons**: An unreviewed change to code that other code depends on.
- **Why not**: It conflicts with the safety goal in [§1](../architecture/01-introduction-and-goals.md).

### Alternative 2: Open a GitHub pull request for the fix
- **Pros**: Review happens in the normal flow. README.md says production would use "a Slack message or a GitHub PR".
- **Cons**: Needs credentials and network access. The demo has neither.
- **Why not**: Not implemented. The method name `_open_pr` describes a pull request, but the code only writes a file (see [§11](../architecture/11-risks-and-technical-debt.md)).

## Consequences
### Positive
- A person decides whether each proposed fix is merged.

### Negative
- Nothing applies a proposed fix automatically. A person must copy it into `target/string_utils.py`.

### Risks
- A proposal can go stale if the target changes after it was written. Nothing checks this.
