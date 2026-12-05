# 7. Deployment view

This section describes how the loop runs. The repository has no hosting, container or CI configuration, so the view is about running it on a maintainer's machine.

**Evidence:** `run_loop.sh`, `loop.py`, `fleet.py`, `README.md`, `.gitignore`

## How it runs

| Mode | Command | Notes |
|---|---|---|
| Single agent loop | `python3 loop.py` | The default. Prints each attempt and writes to the notifications log. Exit code 0 on a pass, 1 when the loop gives up. |
| Automation entry | `./run_loop.sh` | Changes to its own folder and runs `python3 loop.py`. Output is printed. The cron example in its comment sends output to a log file. |
| Fleet sketch | `python3 fleet.py` | Prints three notification lines and exits. It does not fix anything. |

Requirements on the machine: Python 3, Bash, and pytest installed for the Python interpreter that runs the loop. pytest is not declared anywhere.

The deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Scheduling

`run_loop.sh` has an example cron entry in a comment: nightly at 02:00. The repository has no crontab file, so any schedule is set outside the repository.

## Build and packaging

Not applicable: the repository has no build step, package manifest or distribution files.

## Hosting and containers

Not applicable: the repository has no Dockerfile, CI workflow or hosting configuration. Production hosting is unknown.

## Environment variables

Not applicable: the code reads no environment variables. Paths are resolved from the location of `loop.py`, and the Python interpreter for pytest is found through `sys.executable`.

## Files written at run time

| File or folder | Written by | Lifetime |
|---|---|---|
| `RULES.md` | `append_rule` | Kept. Grows with each failed attempt. |
| The `.loop` folder (notifications log and proposal file) | `notify`, `SingleAgentLoop._open_pr` | Kept. Gitignored. |
| Temporary copy of the target files | `SingleAgentLoop._worktree` | Deleted after each attempt. |
