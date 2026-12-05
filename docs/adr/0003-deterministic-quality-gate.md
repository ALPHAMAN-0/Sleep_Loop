# ADR-0003: Deterministic quality gate instead of a model judge

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no repo file records it.

## Context
VISION.md says the definition of done is "checked automatically, never by vibes". RULES.md says to prefer deterministic checks over a plain note. The `Checker.gate()` method in `loop.py` runs three checks in order: `ast.parse`, two lint rules (trailing whitespace and the substring `eval(`), and the full pytest suite. The maker is kept separate from the checker, so the agent that writes a fix never judges it.

## Decision
We decide pass or fail with deterministic checks only. The `Checker` runs parse, lint and the full test suite. A candidate that fails any check is never proposed.

## Alternatives Considered
### Alternative 1: A model reviewer that judges the fix
- **Pros**: Could catch problems the tests do not cover.
- **Cons**: Not repeatable from run to run. Needs network access and an API key.
- **Why not**: VISION.md requires checks that are not a matter of opinion.

### Alternative 2: Tests only, with no parse or lint step
- **Pros**: Simpler gate with one check.
- **Cons**: A syntax error in a candidate would reach the test runner as a confusing failure.
- **Why not**: (inferred) The parse and lint checks are cheap and run before pytest.

## Consequences
### Positive
- The same candidate gets the same result on every run.
- A failing candidate always comes with a reason string that can be stored as a rule.

### Negative
- The gate is only as strong as the test suite. Here it has six tests, all for `slugify()`.
- The lint rules are two substring checks. They also match text inside comments and strings.

### Risks
- If pytest is not installed, the gate reports "a test failed the suite", which is misleading (see [§11](../architecture/11-risks-and-technical-debt.md)).
