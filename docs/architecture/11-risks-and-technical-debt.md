# 11. Risks and technical debt

Each item was seen in the code or the docs. None has been run. Each is ordered roughly by impact.

| # | Risk or debt | Evidence | Suggested mitigation |
|---|--------------|----------|----------------------|
| R1 | Running out of candidates crashes the run without the give-up notice. `MAX_ATTEMPTS` is 8, but there are only four candidates, so the fifth attempt raises `RuntimeError`. The `"loop gave up"` notice is never reached. | `Maker.propose`, `SingleAgentLoop.run`, `MAX_ATTEMPTS` in `loop.py` | Catch `RuntimeError` in `run`, send the give-up notice, and return `False`. |
| R2 | A missing pytest is reported as a failed test. The error text goes to stderr, but the gate only reads stdout, so the reason becomes "a test failed the suite". | `Checker.gate` in `loop.py` | Read stderr too, or check that pytest is importable and report that instead. |
| R3 | pytest is required but not declared. | No manifest in the repo. [ADR-0002](../adr/0002-plain-python-stdlib-no-manifest.md) | Add a requirements file that lists pytest, or note the install step in the README. |
| R4 | The fix proposal method is named `_open_pr`, but it only writes a file. | `SingleAgentLoop._open_pr` | Rename it to something like `_write_proposal`, or implement the pull request step. |
| R5 | The maker loads `VISION.md` and `SKILL.md` into attributes, but `propose` never uses them. The README says the maker "reads" them. | `Maker.__init__` and `Maker.propose` | Use them in the maker, or change the README wording. |
| R6 | The seeded rules above the marker in `RULES.md` are not read by the code. Only learned rules are. | `learned_rules` | Document this clearly, or add a deterministic check for each seeded rule. |
| R7 | The regular expression that recovers dead ends depends on the wording of the rule text. A change in wording silently drops memory. | `SingleAgentLoop.__init__` and `append_rule` in `loop.py` | Store the strategy name in a structured form, or add a test for the wording. |
| R8 | `fleet.py` looks like a multi-agent system, but it only prints messages. The engineering and QA agents are never called. | `FleetOrchestrator.run` in `fleet.py` | Mark it as a sketch in its docstring, or remove it until it does work. |
| R9 | No notification leaves the machine. "Pings you" means a line in a log file. | `notify` in `loop.py` | Add a real channel, or change the README wording. |
| R10 | Overlapping runs can write to RULES.md and the runtime folder at the same time. There is no lock (inferred). | `append_rule`, `notify` | Add a lock file, or refuse to start when one exists. |
| R11 | The lint rule matches the text `eval(` anywhere in a line, including comments and strings. | `Checker.gate` | Use `ast` to look for calls to `eval`. |
| R12 | The target file is broken on purpose. Five of the six tests fail on the committed stub (inferred from reading, not run). | `target/string_utils.py` | This is by design. Keep it, and make sure the docs say so. |
