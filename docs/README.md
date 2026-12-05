# Sleep_Loop: documentation

Sleep_Loop is a small Python demo of a closed, self-learning loop. The loop repairs a broken `slugify()` function, records each failed attempt as a rule, and leaves the merge to a person. The code is at the repository root; the main technologies are Python 3 and Bash, with pytest for the tests.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or scheduling it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside this folder. They were not changed by this documentation work.

- [README.md](../README.md): the project overview, how the loop works, and the poster mapping.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short architecture note written earlier from the repository layout.
- [CLAUDE.md](../CLAUDE.md): run commands and rules for coding agents.
- [VISION.md](../VISION.md): what "done" means for the function under repair.
- [SKILL.md](../SKILL.md): project knowledge that the loop loads on each run.
- [RULES.md](../RULES.md): rules the loop follows. Learned rules are appended below its marker line.
- Short component notes at the repository root (`Automation.md`, `Fleet.md`, `Loop.md`, `Memory.md`, `Skill_Doc.md`, `Target.md`, `Vision_Doc.md`).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `cc8f6d1` | Whole repository. Migrated from the 2026-12-05 layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) to the five pillars. |
