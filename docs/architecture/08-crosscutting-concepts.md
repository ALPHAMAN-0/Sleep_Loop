# 8. Crosscutting concepts

| Concept | How it is handled | Where |
|---|---|---|
| Persistence | Plain text. Rules are appended as bullet lines below a marker in RULES.md. Read back by string splitting and a regular expression. | `loop.py` (`learned_rules`, `append_rule`) |
| Logging and notifications | Each message is printed and appended to the notifications log with a time stamp. The log is the only notification channel. No Slack or GitHub integration exists. | `loop.py` (`notify`) |
| Error handling | The gate turns a syntax error or a failing test into a `(False, reason)` result. Other errors are not caught. Running out of candidates raises `RuntimeError` from `Maker.propose`, which `run` does not catch. | `loop.py` (`Checker.gate`, `Maker.propose`, `SingleAgentLoop.run`) |
| Validation | The gate runs `ast.parse`, checks for trailing whitespace and the text `eval(`, then runs pytest. | `loop.py` (`Checker.gate`) |
| Configuration | Module constants in `loop.py`: paths, notifications log, proposal file and `MAX_ATTEMPTS` = 8. No configuration file. | `loop.py` |
| Isolation | Each attempt works in its own temporary folder, removed in a `finally` block. | `loop.py` (`_worktree`, `run`) |
| Concurrency | No lock on RULES.md or the runtime folder. Two overlapping runs could interleave their writes (inferred). | [§11](11-risks-and-technical-debt.md) |
| Testing | Six pytest tests cover `slugify()`. The loop, the gate, the memory and the fleet have no tests. | `target/test_string_utils.py` |
| Code style | No linter or formatter configuration in the repo. The two lint checks in the gate are the only style rules. | `loop.py` (`Checker.gate`) |
| Security and authentication | Not applicable: there are no users, no network calls and no credentials in the code. | Repo-wide |
| Internationalisation | Not applicable: all messages are English text in the code. | Repo-wide |
