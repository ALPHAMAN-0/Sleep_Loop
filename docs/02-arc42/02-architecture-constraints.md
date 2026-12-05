# 2. Architecture constraints

This section lists the limits that the code and the repository impose on the design.

**Evidence:** `loop.py`, `fleet.py`, `run_loop.sh`, `SKILL.md`, `ARCHITECTURE.md`, `git ls-files`

## Technical constraints

| Constraint | Background / evidence |
|---|---|
| Python 3 scripts. `loop.py` and `fleet.py` import only standard-library modules. | `loop.py` imports; [ADR-0002](../04-adr/0002-plain-python-stdlib-no-manifest.md) |
| Python 3.8 or newer (inferred from the walrus operator `:=` in `SingleAgentLoop.__init__`). | `loop.py` |
| The gate runs pytest with the same interpreter (`sys.executable -m pytest`). pytest must be installed, and no file declares it. | `loop.py` (`Checker.gate`); [ADR-0002](../04-adr/0002-plain-python-stdlib-no-manifest.md) |
| `run_loop.sh` is a Bash script that uses `set -euo pipefail`. | `run_loop.sh` |
| No package manifest, lock file, Makefile, Dockerfile or CI workflow is tracked in git. | `git ls-files` |
| The loop reads `VISION.md`, `SKILL.md` and `RULES.md` from the repository root. Paths are resolved from the folder that holds `loop.py`. | `loop.py` (`ROOT`) |
| The public signature `slugify(text: str) -> str` must not change. | `SKILL.md` |

## Organisational constraints

Not applicable: the repository has no team, process, branch or CI files that set rules for how the work is done.

## Conventions

| Convention | Background / evidence |
|---|---|
| Classes use PascalCase. Functions use snake_case. | `ARCHITECTURE.md`, `loop.py` |
| The maker and the checker are separate classes. The same object never does both. | `README.md`, `loop.py` |
| A proposed fix is never written to the target file. | `README.md`, `CLAUDE.md`, `loop.py` (`SingleAgentLoop._open_pr`) |
| Learned rules go below the marker line in `RULES.md`. Lines above it are written by people. | `RULES.md`, `loop.py` (`learned_rules`) |
| Module constants at the top of `loop.py` hold paths and `MAX_ATTEMPTS`. | `loop.py` |
