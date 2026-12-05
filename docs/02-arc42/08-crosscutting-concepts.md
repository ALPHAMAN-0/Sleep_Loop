# 8. Crosscutting concepts

This section covers the concepts that appear in more than one part of the code.

**Evidence:** `loop.py`, `RULES.md`, `target/test_string_utils.py`, `.gitignore`

### Persistence

Rules are plain text. `append_rule` adds a bullet line below the marker in `RULES.md`, and `learned_rules` reads those lines back by splitting the text. `SingleAgentLoop.__init__` recovers the failed strategy names with a regular expression. Source: `loop.py` (`learned_rules`, `append_rule`), `RULES.md`.

### Logging and notifications

`notify` prints each message and appends it, with a time stamp, to `.loop/notifications.log`. The log is the only notification channel. No Slack, email or GitHub integration exists. Source: `loop.py` (`notify`).

### Error handling

The gate turns a syntax error or a failing test into a `(False, reason)` result, and that result is recorded as a rule. Other errors are not caught. When every candidate name is in the failed set, `Maker.propose` raises `RuntimeError`, which `SingleAgentLoop.run` does not catch. Source: `loop.py` (`Checker.gate`, `Maker.propose`, `SingleAgentLoop.run`).

### Validation

The gate checks the candidate in this order: `ast.parse` for syntax, a lint pass for trailing whitespace and the text `eval(`, and then the pytest suite. Source: `loop.py` (`Checker.gate`).

### Configuration

Module constants in `loop.py` hold the paths, the notifications log, the proposal file and `MAX_ATTEMPTS` (8). There is no configuration file and no environment variable. Source: `loop.py`.

### Isolation

Each attempt works in its own temporary folder, which is removed in a `finally` block. Source: `loop.py` (`SingleAgentLoop._worktree`, `SingleAgentLoop.run`).

### Concurrency

There is no lock on `RULES.md` or the runtime folder. Two overlapping runs could interleave their writes (inferred). See [section 11](11-risks-and-technical-debt.md), R10.

### Testing

Six pytest tests in `target/test_string_utils.py` cover `slugify()`. The loop, the gate, the memory, the proposal and the fleet have no tests. Source: `target/test_string_utils.py`.

### Code style

No linter or formatter configuration is in the repository. The two lint checks in the gate are the only style rules. Source: `loop.py` (`Checker.gate`).

### Security and authentication

Not applicable: the code has no users, makes no network calls and reads no credentials. Source: repository-wide.

### Internationalisation

Not applicable: all messages are English text in the code. Source: repository-wide.
