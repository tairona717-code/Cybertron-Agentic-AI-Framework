# 03 Pipeline (STRATGEN_V1)

## Stages

```
┌─────────────────────────────────────────────────────────────────┐
│  Stage 1: Validate Input                                        │
│  └─ Check ticker format, risk profile, period                   │
├─────────────────────────────────────────────────────────────────┤
│  Stage 2: Fetch Data (MCP/DB)                                   │
│  └─ Price series, financials, chip flows, valuation             │
├─────────────────────────────────────────────────────────────────┤
│  Stage 3: Build Features                                        │
│  └─ Technical indicators, fundamental ratios, chip metrics      │
├─────────────────────────────────────────────────────────────────┤
│  Stage 4: Multi-Agent Reasoning (LLM + SLM)                     │
│  └─ Ironhide generates code, Prowl validates logic              │
├─────────────────────────────────────────────────────────────────┤
│  Stage 5: Guardrails (Schema + Data Grounding)                  │
│  └─ Ratchet validates output against source data                │
├─────────────────────────────────────────────────────────────────┤
│  Stage 6: Emit Output (Text + JSON)                             │
│  └─ Bumblebee formats for human readability                     │
├─────────────────────────────────────────────────────────────────┤
│  Stage 7: Memory Update                                         │
│  └─ Teletraan-1 logs mistakes/patterns/sessions                 │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow
```
Input → Prowl → [Data Agent] → [Analysis Agent] → [Strategy Agent] → Ratchet → Bumblebee → Output
                                                                         ↓
                                                                   Teletraan-1
```
