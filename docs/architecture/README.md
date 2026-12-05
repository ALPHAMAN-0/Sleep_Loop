# Architecture (arc42)

Sleep_Loop is a Python demo of a closed, self-learning loop. The loop repairs a deliberately broken `slugify()` function, learns from each failed attempt by writing rules to `RULES.md`, and writes a passing fix to a proposal file. It never merges. The code is three Python and Bash entry files plus a target module and its tests.

## Sections
1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The decision records are in [../adr/](../adr/README.md). The requirements matrix is in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
