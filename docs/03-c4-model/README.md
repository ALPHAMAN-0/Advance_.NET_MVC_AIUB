# C4 model

The C4 model shows the architecture as a set of maps at different zoom levels: the whole system, its containers, the components inside one container, and the code of one component. The pages in this folder are the single source for the diagrams. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The collection as one box, its learner and the external database | Everyone |
| 2 | [Container](02-container.md) | The seven web applications and the database they use | Technical readers |
| 3 | [Component](03-component.md) | The main parts inside the DatabaseProblems application | Developers |
| 4 | [Code](04-code.md) | The entity and view model of the database exercise | Developers |
| Supplementary | [Deployment](05-deployment.md) | Where the applications run | Developers |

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
4. A diagram shows at most about 15 to 20 elements. Larger areas are split.
5. Names are the same on every level, in arc42 and in the RTM. The names are listed in the [naming table](02-container.md#names).
6. Only what the code or configuration shows is drawn. A system that the code does not call is not drawn.

Labels use the names in the tables. The `(inferred)` mark means that the element or arrow comes from reading the code, not from a running system.
