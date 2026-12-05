# ADR-0005: Learned rules are stored in RULES.md

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no repo file records it.

## Context
Lessons from failed attempts must survive between runs. The README says rules and memory "are not trapped in the chat, they're on disk". `RULES.md` holds seeded rules written by a human above a marker line, and learned rules below it: `<!-- the loop writes below this line -->`. `learned_rules()` reads the lines below the marker. `SingleAgentLoop.__init__` recovers failed strategy names with the regular expression `strategy '([^']+)' fails`. `append_rule()` writes new lines and skips duplicates.

## Decision
We store learned rules as Markdown bullets in `RULES.md`, below the marker line. The loop reads them back at startup with string splitting and one regular expression.

## Alternatives Considered
### Alternative 1: A JSON or SQLite store
- **Pros**: Structured data and no parsing by regex.
- **Cons**: Not readable in the same place as the seeded rules, and needs a second file for humans.
- **Why not**: (inferred) `RULES.md` is also the file that people edit by hand.

### Alternative 2: Keep the memory in the process only
- **Pros**: Nothing to write or parse.
- **Cons**: Lost when the process ends, so the loop repeats old mistakes.
- **Why not**: It conflicts with the learning goal in [§1](../architecture/01-introduction-and-goals.md).

## Consequences
### Positive
- Memory is plain text that people can read and edit.
- The README gives a reset method: delete the lines below the marker.

### Negative
- The regular expression depends on the exact wording of a rule. Changing the wording of the `append_rule` message breaks recovery of dead ends.
- The seeded rules above the marker are not read by the code. Only learned lines are.

### Risks
- Two runs that overlap can append to `RULES.md` at the same time. There is no lock (inferred from the code).
