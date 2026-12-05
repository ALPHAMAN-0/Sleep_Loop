---
status: accepted
date: 2026-07-17
decision-makers: project maintainers
---

# Plain Python scripts using the standard library, no package manifest

## Context and Problem Statement

The loop is a small demo. It consists of two Python scripts (`loop.py`, `fleet.py`), one Bash script (`run_loop.sh`), a target module and its tests. The README says it runs with `python3 loop.py` and needs no API key. How should the project be packaged, and which dependencies may it declare?

## Decision Drivers

* The demo should run with one command.
* No network access and no API key are needed.
* The code should stay short enough to read in one sitting.

## Considered Options

* Plain Python 3 scripts that use only the standard library, with no package manifest
* A packaged project with `pyproject.toml` and pinned dependencies
* A model SDK for the maker

## Decision Outcome

Chosen option: "Plain Python 3 scripts that use only the standard library", because the README presents the demo as one command, and the only tool outside the standard library (pytest) is run as a subprocess by the quality gate.

### Consequences

* Good, because the loop needs no install step beyond Python 3.
* Good, because the code is short and easy to read.
* Bad, because pytest is not declared anywhere. A missing pytest is reported as a failed test (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R2).
* Bad, because the minimum Python version is not stated. The walrus operator in `loop.py` implies Python 3.8 or newer (inferred).

### Confirmation

`loop.py` and `fleet.py` import only standard-library modules (`ast`, `re`, `shutil`, `subprocess`, `sys`, `tempfile`, `datetime`, `pathlib`). No manifest file (`pyproject.toml`, `requirements.txt`, `package.json`) is tracked in git. A new dependency comes with a new ADR.

## Pros and Cons of the Options

### A packaged project with pyproject.toml and pinned dependencies

* Good, because installs are reproducible and pytest would be declared, not assumed.
* Bad, because it adds files and a setup step to a demo that is meant to run in one command (inferred).

### A model SDK for the maker

* Good, because the maker would be a real agent, as the README describes for production.
* Bad, because it needs network access and an API key. The README says the demo runs without an API, so the maker is a fixed list of candidate fixes in `loop.py`.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `loop.py` (imports, walrus operator in `SingleAgentLoop.__init__`), `fleet.py`, `run_loop.sh`, `README.md`. The first git evidence is commit `7ce489b` (2026-07-17), which added `loop.py`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risk: without a pinned pytest version, the gate's result can change with the Python or pytest version on the machine that runs it.
