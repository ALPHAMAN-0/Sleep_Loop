# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| Attempt | One pass through the loop: copy, propose, gate, then learn or stop. Up to `MAX_ATTEMPTS`. |
| Candidate | One of the four fixed versions of `slugify()` in `Maker.CANDIDATES`. |
| Checker | The class that runs the gate. Never the same object as the maker. |
| Closed loop | A loop with a fixed goal, fixed steps, an automatic check and a bounded number of attempts. |
| Dead end | A strategy recorded in RULES.md as failed. The loop does not try it again. |
| Fleet | A multi-agent shape in `fleet.py`. It is a sketch only. |
| Gate | The three checks in `Checker.gate`: parse, lint and the test suite. |
| Learned rule | A bullet below the marker line in RULES.md, written by `append_rule`. |
| Maker | The class that proposes the next untried candidate. A fixed list here, not a model. |
| Marker line | The text `the loop writes below this line` in RULES.md. Learned rules go below it. |
| Proposal | The candidate fix for a passing run. Written to a file in the runtime folder, not merged. |
| Runtime folder | The gitignored folder named .loop, created when the loop runs. |
| Seeded rule | A rule written by a person above the marker line in RULES.md. |
| Target | The code under repair: `target/string_utils.py` and its tests. |
| Throwaway copy | The temporary folder that an attempt works in. Also called a worktree in the README. |
| ADR | Architecture Decision Record. A short file that records one decision. See [the ADR index](../adr/README.md). |
| arc42 | The architecture documentation template used in this docs folder. See [the arc42 index](README.md). |
| RTM | Requirements traceability matrix. See [the RTM](../requirements/traceability-matrix.md). |
| Cron | A time-based job scheduler on Unix. Used by the example entry in run_loop.sh. |
| Mermaid | A text format for diagrams. Used in these docs. |
