# C4 model

The C4 model shows a software architecture as maps at different zoom levels, like a street map and then a city map. Each page here is one level. The arc42 pages and the ADRs link to these diagrams instead of copying them.

| Level | Diagram | Page |
|-------|---------|------|
| 1 | System Context: the system, its users and the external systems | [01-system-context](01-system-context.md) |
| 2 | Container: the runnable parts and the files they use | [02-container](02-container.md) |
| 3 | Component: the main parts inside one container | [03-component](03-component.md) |
| 4 | Code: classes or entities, only where it helps | [04-code](04-code.md) |
| + | Deployment: where the containers run | [05-deployment](05-deployment.md) |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. Each diagram has at most about 15 to 20 elements.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM.
6. Only what exists is drawn. An arrow that the code does not show directly is marked `(inferred)`.
