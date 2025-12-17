# Cybertron Framework Architecture Overview

## System Flow Diagram

```mermaid
flowchart LR
  U[Human / Optimus Prime\nGoal & Constraints] --> R[Router / Prowl\nIntent → Pipeline]

  subgraph GOV[Governance Layer]
    O[Data Tracks\nTask Orders]:::box
    P[specs/\nPRD/SA/SD]:::box
    S[Security Guide\ndocs/]:::box
  end

  R --> O
  R --> P
  R --> S

  O --> PL[Pipeline Orchestrator]
  P --> PL
  S --> G[Guardrails / Ratchet\nGrounding + Schema + Safety]

  subgraph EXEC[Execution Layer]
    DA[Data Agent\nWheeljack\nMCP/DB Fetch]:::agent
    AA[Analysis Agent\nIronhide\nFeatures/Indicators]:::agent
    SA[Strategy Agent\nIronhide\nValue/Momo/Balanced]:::agent
    RA[Report Agent\nBumblebee\nText + JSON]:::agent
  end

  PL --> DA --> AA --> SA --> G --> RA --> OUT[Output\nReport/JSON/UI]:::box

  subgraph MEM[Memory Layer / Teletraan-1]
    M1[mistakes/]:::box
    M2[patterns/]:::box
    M3[sessions/]:::box
  end

  G --> MEM
  MEM --> PL

  subgraph QA[Quality Layer]
    T[tests/\nunit + integration + e2e]:::box
  end

  OUT --> T
  T --> PL

  classDef agent fill:#eef,stroke:#66f,stroke-width:1px;
  classDef box fill:#efe,stroke:#6a6,stroke-width:1px;
```

## Layer Descriptions

| Layer | Purpose | Key Components |
|-------|---------|----------------|
| **Governance** | Rules, specs, security | ALLSPARK.md, data_tracks.md, Security Guide |
| **Execution** | Task processing | Wheeljack, Ironhide, Bumblebee |
| **Quality** | Validation | Ratchet, tests/ |
| **Memory** | Learning & history | Teletraan-1, memory/ |

## Hub-and-Spoke Model

All agent communication flows through **Prowl** (the Router):

```
                    ┌──────────┐
                    │  Prowl   │
                    │ (Router) │
                    └────┬─────┘
         ┌───────┬───────┼───────┬───────┐
         ▼       ▼       ▼       ▼       ▼
    Ironhide  Ratchet  Bumblebee Wheeljack Teletraan-1
```

No direct agent-to-agent communication. This prevents:
- Drift from original goals
- Conflicting instructions
- Untraceable decisions
