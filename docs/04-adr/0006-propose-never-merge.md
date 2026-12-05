---
status: accepted
date: 2026-07-17
decision-makers: project maintainers
---

# The loop proposes fixes and never merges them

## Context and Problem Statement

`run_loop.sh` is meant to run on a schedule, with no person present. A change to the target code that nobody reviews would ship unseen. What should a passing run do with its fix?

## Decision Drivers

* No unreviewed change may reach the target code.
* The run must still produce a usable result.
* The maintainer must be told when a fix is ready.

## Considered Options

* Write the passing fix to a proposal file and print a notification; never edit the target or merge
* Write the fix into the target and commit it
* Open a GitHub pull request for the fix

## Decision Outcome

Chosen option: "Write the passing fix to a proposal file and print a notification; never edit the target or merge", because a person decides whether each fix is merged, and the run still leaves a ready fix to review.

### Consequences

* Good, because a person decides whether each proposed fix is merged.
* Bad, because nothing applies a proposed fix automatically. A person must copy it into `target/string_utils.py`.

### Confirmation

`SingleAgentLoop._open_pr` writes only the proposal file in the runtime folder and calls `notify`. `loop.py` contains no git command and writes nothing under `target/`. No automated test checks this (see the [RTM](../05-rtm/README.md#functional-requirements), FR-08).

## Pros and Cons of the Options

### Write the fix into the target and commit it

* Good, because the fix is applied without a person.
* Bad, because it makes an unreviewed change to code that other code depends on. It conflicts with the safety goal in [arc42 section 1](../02-arc42/01-introduction-and-goals.md).

### Open a GitHub pull request for the fix

* Good, because review happens in the normal flow. The README says production would use "a Slack message or a GitHub PR".
* Bad, because it needs credentials and network access, and the demo has neither. This option is not implemented; the method name `_open_pr` describes a pull request, but the code only writes a file.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `loop.py` (`SingleAgentLoop._open_pr`), `README.md`, `VISION.md`. The first git evidence is commit `7ce489b` (2026-07-17). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: a proposal can go stale if the target changes after it was written. Nothing checks this.
