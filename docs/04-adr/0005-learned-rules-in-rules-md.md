---
status: accepted
date: 2026-07-17
decision-makers: project maintainers
---

# Learned rules are stored in RULES.md

## Context and Problem Statement

Lessons from failed attempts must survive between runs, or the loop repeats old mistakes. Where should the loop keep this memory, and in what form?

## Decision Drivers

* Memory must outlive the process.
* People must be able to read and edit it.
* The loop must be able to read it back without extra tools.

## Considered Options

* Markdown bullets in `RULES.md`, below a marker line
* A JSON or SQLite store
* Memory kept in the process only

## Decision Outcome

Chosen option: "Markdown bullets in `RULES.md`, below a marker line", because the file is plain text that people also edit by hand, and the loop reads it back with string splitting and one regular expression.

### Consequences

* Good, because memory is plain text that people can read and edit.
* Good, because the README gives a reset method: delete the lines below the marker.
* Bad, because the regular expression depends on the exact wording of a rule. Changing the wording in `append_rule` breaks recovery of dead ends.
* Bad, because the seeded rules above the marker are not read by the code. Only the learned lines are.

### Confirmation

`learned_rules` reads only the lines below the marker `the loop writes below this line -->`. `SingleAgentLoop.__init__` recovers failed strategy names with the pattern `strategy '([^']+)' fails`. No automated test covers either function (see the [RTM](../05-rtm/README.md#functional-requirements), FR-07).

## Pros and Cons of the Options

### A JSON or SQLite store

* Good, because the data is structured and needs no regular expression.
* Bad, because it is not in the same file as the seeded rules, so people need a second file (inferred).

### Memory kept in the process only

* Good, because there is nothing to write or parse.
* Bad, because the memory is lost when the process ends, so the loop repeats old mistakes. It conflicts with the learning goal in [arc42 section 1](../02-arc42/01-introduction-and-goals.md).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `RULES.md`, `loop.py` (`learned_rules`, `append_rule`, `SingleAgentLoop.__init__`), `README.md`. The first git evidence is the commit that added `RULES.md`, `7ce489b` (2026-07-17). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: two runs that overlap can append to `RULES.md` at the same time. There is no lock (inferred from the code).
