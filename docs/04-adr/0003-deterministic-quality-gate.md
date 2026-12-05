---
status: accepted
date: 2026-07-17
decision-makers: project maintainers
---

# Deterministic quality gate instead of a model judge

## Context and Problem Statement

`VISION.md` defines done as "checked automatically, never by vibes". `RULES.md` says to prefer deterministic checks over a plain note. The loop needs a way to decide whether a candidate fix passes. Which checks decide, and who runs them?

## Decision Drivers

* The same candidate must get the same result on every run.
* No network access and no API key.
* The maker that writes a fix must never judge it.

## Considered Options

* A deterministic gate: parse, lint and the full pytest suite
* A model reviewer that judges the fix
* Tests only, with no parse or lint step

## Decision Outcome

Chosen option: "A deterministic gate: parse, lint and the full pytest suite", because it gives the same result for the same candidate, needs no network, and matches the definition of done in `VISION.md`.

### Consequences

* Good, because the same candidate gets the same result on every run (with the same pytest).
* Good, because a failing candidate always comes with a reason string, and that reason is stored as a rule by `append_rule`.
* Bad, because the gate is only as strong as its test suite. Here the suite has six tests, all for `slugify()`.
* Bad, because the lint rules are two substring checks. They also match text inside comments and strings.

### Confirmation

`Checker.gate` returns before `SingleAgentLoop._open_pr` on any failure. The test suite in `target/test_string_utils.py` is the contract. No automated test checks the gate itself (see the [RTM](../05-rtm/README.md#functional-requirements), FR-09).

## Pros and Cons of the Options

### A model reviewer that judges the fix

* Good, because it could catch problems that the tests do not cover.
* Bad, because the result is not repeatable from run to run, and it needs network access and an API key.
* Bad, because `VISION.md` requires checks that are not a matter of opinion.

### Tests only, with no parse or lint step

* Good, because the gate has one check and is simpler.
* Bad, because a syntax error would reach the test runner as a confusing failure (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `loop.py` (`Checker.gate`, `Maker`, `SingleAgentLoop._open_pr`), `VISION.md`, `RULES.md`. The first git evidence is commit `7ce489b` (2026-07-17). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: if pytest is not installed, the gate reports "a test failed the suite", which is misleading (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R2).
