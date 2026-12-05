# ADR-0002: Plain Python scripts using the standard library, no package manifest

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no repo file records it.

## Context
The repo is a small demo. It has two Python scripts (`loop.py` and `fleet.py`), one Bash script (`run_loop.sh`), a tiny target module and its tests. `loop.py` imports only standard-library modules (ast, re, shutil, subprocess, sys, tempfile, datetime, pathlib). The README says the demo runs with `python3 loop.py` and needs no API. The repo has no package manifest (no Python project file, requirements file or Node package file).

## Decision
We write the loop as plain Python 3 scripts that use only the standard library. The repo has no package manifest. The one tool outside the standard library is pytest, which the quality gate runs as a subprocess.

## Alternatives Considered
### Alternative 1: A packaged project with pyproject.toml and pinned dependencies
- **Pros**: Reproducible installs. pytest would be declared, not assumed.
- **Cons**: More files and a setup step for a demo that is meant to run in one command.
- **Why not**: (inferred) The README presents the demo as a single command to run.

### Alternative 2: A model SDK for the maker
- **Pros**: The maker would be a real agent, as the README describes for production.
- **Cons**: Needs network access and an API key.
- **Why not**: The README says the demo runs with no API. The maker is a fixed ladder of candidate fixes in `loop.py`.

## Consequences
### Positive
- The loop needs no install step beyond Python 3.
- The code is short and easy to read in one sitting.

### Negative
- pytest is not declared anywhere. A missing pytest is reported as a failing test (see the risks in [§11](../architecture/11-risks-and-technical-debt.md)).
- The minimum Python version is not stated. The walrus operator in `loop.py` implies Python 3.8 or newer (inferred).

### Risks
- Without a pinned version, behaviour can change with the Python or pytest version on the machine that runs it.
