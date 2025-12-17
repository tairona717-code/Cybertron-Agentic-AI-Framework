# 02 Router Trace

## Routing Decision
- **Intent Class**: `strategy_generation`
- **Pipeline**: `STRATGEN_V1`
- **Confidence**: 0.92

## Why This Pipeline
- Requires data aggregation (valuation + technical + chip + fundamentals)
- Output needs dual format (text + JSON)
- Needs guardrails (no hallucination / no leverage)

## Fallback / Degrade Plan
- If fundamentals missing: Degrade to "Technical + Chip" strategy, explicitly note limitations
- If data delayed: Return "provisional strategy" + pending fields list

## Prowl's Decision Log
```
[TRACK_ID] TRACK-20251217-001
[FROM] Prowl
[TO] Teletraan-1
[DIRECTIVE] LOG_ROUTING_DECISION
[PAYLOAD]
  selected_pipeline: STRATGEN_V1
  reason: "Full data available, standard strategy generation flow"
  fallback_triggered: false
```
