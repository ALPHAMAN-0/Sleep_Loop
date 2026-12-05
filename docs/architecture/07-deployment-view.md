# 7. Deployment view

## How it runs
| Mode | Command | Notes |
|---|---|---|
| Single agent loop | `python3 loop.py` | Default. Prints each attempt and writes to the notifications log. Exit code 0 on pass, 1 when it gives up. |
| Automation entry | `./run_loop.sh` | Changes to its own folder, then runs `python3 loop.py`. Output is printed. The cron example in its comments redirects output to a log file. |
| Fleet sketch | `python3 fleet.py` | Prints three notification lines and exits. It does not fix anything. |

Requirements on the machine: Python 3, Bash, and pytest installed for the Python interpreter that runs the loop. pytest is not declared anywhere.

## Scheduling
`run_loop.sh` has an example cron entry in a comment: nightly at 02:00. The repo has no crontab file, so the schedule is set outside the repo. Source: [run_loop.sh](../../run_loop.sh).

## Build and packaging
Not applicable: the repo has no build step, package manifest or distribution files.

## Hosting and containers
Not applicable: the repo has no Dockerfile, CI workflow or hosting configuration.

## Environment variables
Not applicable: the code reads no environment variables. Paths are resolved from the location of `loop.py`, and the Python interpreter is found through `sys.executable`.

## Files written at run time
| File or folder | Written by | Lifetime |
|---|---|---|
| RULES.md | `append_rule` | Kept. Grows with each failed attempt. |
| The .loop folder (notifications log and proposal file) | `notify`, `_open_pr` | Kept. Gitignored. |
| Temporary copy of the target files | `_worktree` | Deleted after each attempt. |
