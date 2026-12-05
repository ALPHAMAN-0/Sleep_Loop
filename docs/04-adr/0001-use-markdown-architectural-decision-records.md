---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Sleep_Loop's design choices (a fixed goal, a deterministic gate, a proposal that is never merged) are visible in the code, but their reasons and the options that were rejected are not written down anywhere. How should decisions be recorded so that they stay next to the code and can be reviewed with it?

## Decision Drivers

* Records must live in the repository, next to the code they describe.
* A reader must see the options that were considered, not only the result.
* A replaced decision must stay visible, with its status.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs in a folder of their own
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown in the repository, it has a standard structure for options and trade-offs, and it is reviewed with the code change it describes.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because a new contributor can read why the loop is built the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture (a new framework, a new external system, a changed decision) comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short and widely known.
* Bad, because it has no standard place for decision drivers or for the pros and cons of each option (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit outside the repository.
* Bad, because it is not versioned with the code and can drift from it.

### No written records

* Good, because there is nothing to maintain.
* Bad, because the reasons behind the design are lost. The README mixes description with design choices, so a change of choice is hard to spot (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/README.md`, `README.md`, `VISION.md`, `ARCHITECTURE.md`. The date is the commit that added the records (`cc8f6d1`), the earliest git evidence of this decision.

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The number is kept; the format changed to MADR and the file name changed with it. The original reasoning was not recorded; points marked (inferred) are reconstructed.

See the [ADR index](README.md) and the MADR site: https://adr.github.io/madr/
