# 1. Introduction and goals

## Purpose
Sleep_Loop is a small Python demo of a closed, self-learning loop. The loop repairs a deliberately broken `slugify()` function. Each failed attempt becomes a rule in `RULES.md`, so later runs skip that strategy. A passing fix is written to a proposal file. The loop never edits the target file and never merges. Sources: [README.md](../../README.md), [VISION.md](../../VISION.md).

## Key features
- Tries up to `MAX_ATTEMPTS` (8) attempts, using four candidate fixes in a fixed order.
- Checks each candidate with a deterministic gate: parse, two lint rules and the full pytest suite.
- Stores failed strategies as rules in `RULES.md` and skips them on later runs.
- Runs each attempt in a temporary copy of the target files.
- Prints progress and appends it to a notifications log.
- Includes `fleet.py`, a sketch of a multi-agent shape. It is a stub.

## Quality goals
| Priority | Goal | Source |
|---|---|---|
| 1 | **Safety**: a run never changes the target code or merges a fix | [ADR-0006](../adr/0006-propose-never-merge.md), VISION.md |
| 2 | **Verifiability**: pass or fail comes from deterministic checks only | [ADR-0003](../adr/0003-deterministic-quality-gate.md), VISION.md |
| 3 | **Learning**: failed strategies persist across runs | [ADR-0005](../adr/0005-learned-rules-in-rules-md.md), README.md |
| 4 | **Repeatability**: a run needs no network access and no API key | [ADR-0002](../adr/0002-plain-python-stdlib-no-manifest.md), README.md |

Details are in [§10](10-quality-requirements.md).

## Stakeholders
| Role | Expectation |
|---|---|
| Repository maintainer | Reviews the proposal file and merges the fix by hand. Reads the notifications log. |
| Reader of the README | Learns how loop engineering concepts map to code. The README refers to a poster that is not in the repo. |
| Person who sets up the schedule | Wires `run_loop.sh` into cron or another scheduler. The repo has no schedule file. |
