# First Campaign — Evidence Chain

This folder demonstrates how the **Cybertron Agentic AI Framework** flows from requirements to verifiable output:

```
User Request → Router (Prowl) → Pipeline → Multi-Agent → Atomics → Cache/Tools → Output → Memory (Teletraan-1)
```

## Goal
- Let external engineers understand the system flow in 3 minutes
- No proprietary secrets exposed (use anonymized/mock data)

## Directory Contents

| File | Description |
|------|-------------|
| `01_input.md` | User request (anonymized) |
| `02_router_trace.md` | Routing decision (why this pipeline) |
| `03_pipeline.md` | Pipeline stages and data flow |
| `04_agents.md` | Multi-agent collaboration (LLM + SLM) |
| `05_atomics.md` | Atomic task unit list |
| `06_cache_and_prompts.md` | Bullet prompt / input cache rules |
| `07_tools_and_db_calls.md` | Function calls / DB calls (sanitized) |
| `08_output.md` | Final output (text + JSON) |
| `09_memory_updates.md` | Memory updates (mistakes/patterns/sessions) |
| `10_e2e_test.md` | E2E test (acceptance script/conditions) |
