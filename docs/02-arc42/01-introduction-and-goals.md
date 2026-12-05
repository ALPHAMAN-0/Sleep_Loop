# 1. Introduction and goals

Sleep_Loop is a small Python demo of a closed, self-learning loop that repairs a deliberately broken `slugify()` function.

**Evidence:** `README.md`, `VISION.md`, `target/string_utils.py`, `loop.py`

## Requirements overview

The loop does the following. The full list with IDs is in the [RTM](../05-rtm/README.md).

- Tries up to `MAX_ATTEMPTS` (8) attempts, using four candidate fixes in a fixed order (FR-05).
- Checks each candidate with a deterministic gate: parse, two lint checks, then the full pytest suite (FR-09, FR-15).
- Writes each failed strategy as a rule to `RULES.md`, and skips those strategies on later runs (FR-06, FR-07).
- Runs each attempt in a temporary copy of the target files (FR-10).
- Writes a passing fix to a proposal file in `.loop/`, and leaves `target/string_utils.py` unchanged (FR-08).
- Prints progress and appends it to the notifications log in `.loop/` (FR-11).
- Starts from `run_loop.sh` (FR-12). `fleet.py` is a sketch of a multi-agent shape and is a stub (FR-14).

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|---|---|---|---|
| 1 | Reliability: a run never changes the target code or merges a fix | Stated in `VISION.md` and `README.md`; the proposal file is the only output ([ADR-0006](../04-adr/0006-propose-never-merge.md)) | [FR-08](../05-rtm/README.md#functional-requirements) |
| 2 | Functional suitability: pass or fail comes only from deterministic checks | `VISION.md` definition of done; the gate in `Checker.gate` ([ADR-0003](../04-adr/0003-deterministic-quality-gate.md)) | [FR-09](../05-rtm/README.md#functional-requirements), [FR-15](../05-rtm/README.md#functional-requirements) |
| 3 | Maintainability: failed strategies persist as readable rules, so later runs do not repeat them (inferred category) | README "self-learning"; rules are plain text ([ADR-0005](../04-adr/0005-learned-rules-in-rules-md.md)) | [FR-06](../05-rtm/README.md#functional-requirements), [FR-07](../05-rtm/README.md#functional-requirements) |
| 4 | Portability: runs with Python 3 and no network access or API key | README says the demo needs no API; no network calls in the code ([ADR-0002](../04-adr/0002-plain-python-stdlib-no-manifest.md)) | [NFR-01](../05-rtm/README.md#non-functional-requirements) |

Details are in [section 10](10-quality-requirements.md).

## Stakeholders

| Role | Expectation |
|---|---|
| Maintainer | Starts the loop, reads the notifications log and the proposal file, and copies an accepted fix into `target/` by hand. |
| Reader | Learns how the loop engineering ideas in the README map to code. The README refers to a poster that is not in the repository. |
| Operator | Sets up a schedule. The repository has only a cron example in a comment in `run_loop.sh`. |
