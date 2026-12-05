# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is when this record was written, which is the earliest evidence of it in the repo.

## Context
The repo explains how the loop works in README.md, VISION.md and the root ARCHITECTURE.md. Those notes describe what the code does, but they do not record the choices behind it, their alternatives, or their status. A later change could quietly reverse a rule such as "the loop never merges" without anyone noticing.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, one file per decision, in the Nygard format from adr.github.io.

## Alternatives Considered
### Alternative 1: Keep decisions only in README prose
- **Pros**: No extra files. The README already explains the design.
- **Cons**: No status, no numbering, and no place to record a superseded decision.
- **Why not**: (inferred) The README mixes description with design choices, so changes to a choice are hard to spot.

### Alternative 2: Keep decisions in an external wiki
- **Pros**: Easy to edit outside the repo.
- **Cons**: Not versioned with the code. It can drift from the code that it describes.
- **Why not**: (inferred) The repo is meant to be self-contained, and the docs-as-code rule keeps docs in the same pull request as the code.

## Consequences
### Positive
- Decisions are versioned with the code and reviewed in the same pull request.
- Each decision has a status, so a reader can see which ones still apply.

### Negative
- Every new decision needs a new file and an index row.

### Risks
- Records drift if a change in behaviour does not come with an ADR. The docs README sets the rule that a new decision gets a new ADR.
