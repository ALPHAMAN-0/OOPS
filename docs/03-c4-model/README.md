# C4 model

The C4 model shows the architecture as maps at different zoom levels, from the whole system down to its code. This repository is a set of Java lesson programs, so the levels are small. Level 1 and Level 2 are the main pages. The names used in these diagrams are the same in every other page of these docs.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The lesson repository as one box, its people and the external tools it uses | Everyone |
| 2 | [Container](02-container.md) | The runnable parts: the lesson programs and the two Maven modules | Technical people |
| 3 | [Component](03-component.md) | The topic folders and the classes of the demo programs | Developers |
| 4 | [Code](04-code.md) | Not applicable here: there is no domain model | Developers |
| + | [Deployment](05-deployment.md) | Where the programs run: the learner's machine | Developers |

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
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. The same names are used in all levels, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code, configuration or the README. Platform behaviour that the code does not call directly is marked `(inferred)`.

The repository has no data store, no network service and no database. The data store box is not used.

**Evidence:** `README.md`, `BASIC/`, `Java OOPS and Some Probelms/Inharitance/pom.xml`, `Java OOPS and Some Probelms/Class_And_Objects/pom.xml`
