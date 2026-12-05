# 12. Glossary

Terms as they are used in this repository.

| Term | Meaning in this repo |
|------|----------------------|
| ADR | Architecture Decision Record. One short file that records one decision. See the [ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. See the [arc42 index](README.md). |
| Attempt | One pass through the loop: copy, propose, gate, then learn or stop. There are up to `MAX_ATTEMPTS`. |
| Attempt workspace | The temporary folder that one attempt works in. The README calls it a worktree. |
| C4 model | The diagram set that shows the architecture level by level. See the [C4 model](../03-c4-model/README.md). |
| Candidate | One of the four fixed versions of `slugify()` in `Maker.CANDIDATES`. |
| Checker | The class that runs the gate. It is never the same object as the maker. |
| Closed loop | A loop with a fixed goal, fixed steps, an automatic check and a bounded number of attempts. |
| Cron scheduler | A time-based job scheduler on Unix. The example entry in `run_loop.sh` is a comment. |
| Dead end | A strategy recorded in `RULES.md` as failed. The loop does not try it again. |
| Fleet sketch | The multi-agent shape in `fleet.py`. It is a sketch only. |
| Gate | The three checks in `Checker.gate`: parse, lint and the test suite. |
| Learned rule | A bullet below the marker line in `RULES.md`, written by `append_rule`. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Maker | The class that proposes the next untried candidate. In this repository it is a fixed list, not a model. |
| Marker line | The text `the loop writes below this line` in `RULES.md`. Learned rules go below it. |
| Mermaid | A text format for diagrams. The diagrams in these docs use it. |
| Proposal | The candidate fix for a passing run. It is written to a file in the runtime folder and not merged. |
| Rules Memory | The file `RULES.md`, which holds the seeded and learned rules. |
| Runtime folder | The gitignored folder `.loop`, created when the loop runs. |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md). |
| Seeded rule | A rule written by a person above the marker line in `RULES.md`. |
| Target code | The code under repair: `target/string_utils.py` and its tests. |
