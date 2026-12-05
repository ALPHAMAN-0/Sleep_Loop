# 2. Architecture constraints

## Technical constraints
| Constraint | Source |
|---|---|
| Python 3 scripts. `loop.py` and `fleet.py` import only standard-library modules. | [loop.py](../../loop.py), [ADR-0002](../adr/0002-plain-python-stdlib-no-manifest.md) |
| Python 3.8 or newer (inferred from the walrus operator in `loop.py`). | [loop.py](../../loop.py) |
| The gate runs pytest through the same Python interpreter (`sys.executable -m pytest`). pytest must be installed, and no file declares it. | [loop.py](../../loop.py) |
| `run_loop.sh` is a Bash script that uses `set -euo pipefail`. | [run_loop.sh](../../run_loop.sh) |
| No package manifest, lock file, Makefile or Dockerfile exists in the repo. | Repo file listing; [ARCHITECTURE.md](../../ARCHITECTURE.md) |
| The loop reads `VISION.md`, `SKILL.md` and `RULES.md` from the repo root. Paths are resolved from the folder that holds `loop.py`. | [loop.py](../../loop.py) |
| The public signature `slugify(text: str) -> str` must not change. | [SKILL.md](../../SKILL.md) |

## Organisational constraints
Not applicable: the repo has no team, process, branch or CI files that set rules for how work is done.

## Conventions
| Convention | Source |
|---|---|
| Classes use PascalCase. Functions use snake_case. | [ARCHITECTURE.md](../../ARCHITECTURE.md), [loop.py](../../loop.py) |
| The maker and the checker are separate classes. The same agent never does both. | [README.md](../../README.md) |
| A proposed fix is never written to the target file. | [README.md](../../README.md), [CLAUDE.md](../../CLAUDE.md) |
| Learned rules go below the marker line in `RULES.md`. Lines above it are human-written. | [RULES.md](../../RULES.md) |
