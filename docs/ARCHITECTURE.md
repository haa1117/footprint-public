# Architecture

Screens call a pure calculation engine that reads bundled factor data.

![System overview](../assets/diagrams/system-overview.svg)

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Calculator"]
        N0_1["Log"]
        N0_2["Breakdown"]
        N0_3["Reduce"]
    end
    subgraph L1["State"]
        N1_0["Riverpod"]
        N1_1["go_router"]
    end
    subgraph L2["Calculation"]
        N2_0["Footprint engine"]
        N2_1["Factors"]
        N2_2["Proration"]
    end
    subgraph L3["Services"]
        N3_0["Firebase"]
        N3_1["Sign-in"]
        N3_2["Analytics"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

## Layers

| Layer | Parts |
|---|---|
| Screens | Calculator, Log, Breakdown, Reduce |
| State | Riverpod, go_router |
| Calculation | Footprint engine, Factors, Proration |
| Services | Firebase, Sign-in, Analytics |

## Main flow

1. The user answers questions about habits.
2. Logs add real bills, trips and purchases.
3. The engine prorates and combines them by month.
4. Breakdown, grade and actions are derived from the result.

The labels here are conceptual. They do not reproduce production identifiers.
