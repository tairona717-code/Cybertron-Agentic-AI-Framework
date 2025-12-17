# 04 Agents

## Role Mapping (Cybertron Edition)

| Role | Cybertron Agent | Responsibility |
|------|-----------------|----------------|
| Orchestrator/Router | **Prowl** | Intent parsing, pipeline selection, task routing |
| Data Agent | **Wheeljack** | Fetch price/volume/financials/chip data via MCP/DB |
| Analysis Agent | **Ironhide** | Compute indicators, build features |
| Strategy Agent | **Ironhide** | Generate three strategies (Value/Momentum/Balanced) |
| Guardrail Agent | **Ratchet** | Data grounding + schema validation |
| Report Agent | **Bumblebee** | Human-readable text + JSON output |
| Memory Agent | **Teletraan-1** | Log decisions, errors, patterns |

## LLM + SLM Split

| Model Type | Use Cases |
|------------|-----------|
| **SLM** (Small Language Model) | Fast classification, schema checks, simple computations |
| **LLM** (Large Language Model) | Long-form reasoning, strategy narrative, edge-case explanation |

## Example Data Track Flow
```
Prowl → Wheeljack: FETCH_DATA
Wheeljack → Prowl: [STATUS: SUCCESS, data_paths: [...]]
Prowl → Ironhide: GENERATE_CODE (feature computation)
Ironhide → Prowl: [STATUS: SUCCESS, output: features.json]
Prowl → Ironhide: GENERATE_STRATEGY
Ironhide → Prowl: [STATUS: SUCCESS, output: strategies.json]
Prowl → Ratchet: VALIDATE_OUTPUT
Ratchet → Prowl: [STATUS: SUCCESS, grounding_check: PASSED]
Prowl → Bumblebee: FORMAT_REPORT
Bumblebee → Prowl: [STATUS: SUCCESS, output: report.md + report.json]
Prowl → Teletraan-1: LOG_SESSION
```
