# C4 Deployment: how Sleep_Loop runs

This supplementary diagram shows where the containers run. The repository has no hosting, container or CI files, so the only evidence is how the README and `run_loop.sh` say to run the loop: by hand, or from a scheduler set outside the repo. Production hosting is unknown.

```mermaid
flowchart TB
    subgraph machine ["Maintainer machine [Deployment node: any machine with Python 3 and pytest]"]
        auto["<b>Automation Script</b><br/>[Container: Bash run_loop.sh]"]
        loop["<b>Loop Script</b><br/>[Container: Python 3 loop.py]"]
        files[("<b>Local files</b><br/>[Container: RULES.md, target/, .loop/]")]
    end
    cron["<b>Cron entry</b><br/>[External System: scheduler outside the repo, inferred]"]

    cron -.->|"Starts at 02:00 in the example comment using<br/>[shell]"| auto
    auto -->|"Runs python3 loop.py using<br/>[shell]"| loop
    loop -->|"Reads and writes using<br/>[file I/O]"| files

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class auto,loop,files c4container
    class cron c4external
    style machine fill:none,stroke:#444444
```

Legend: the Maintainer machine is any computer with Python 3, Bash and pytest installed for the interpreter that runs `loop.py`. The cron entry is only an example in a comment in `run_loop.sh`.

**Evidence:** `run_loop.sh`, `README.md`, `.gitignore`
