# 05 Atomics (Task Units)

## Atomic Task List

Each atomic is a **single, testable unit** that can succeed or fail independently.

| ID | Atomic Name | Owner | Description |
|----|-------------|-------|-------------|
| A01 | `validate_ticker` | Prowl | Check ticker format and existence |
| A02 | `fetch_price_series` | Wheeljack | Get OHLCV data for period |
| A03 | `fetch_valuation_metrics` | Wheeljack | Get P/E, P/B, dividend yield |
| A04 | `fetch_chip_summary` | Wheeljack | Get institutional/foreign flows |
| A05 | `fetch_fundamentals` | Wheeljack | Get revenue, EPS, margins |
| A06 | `build_features` | Ironhide | Compute technical indicators |
| A07 | `generate_value_strategy` | Ironhide | Create value-based strategy |
| A08 | `generate_momentum_strategy` | Ironhide | Create momentum-based strategy |
| A09 | `generate_balanced_strategy` | Ironhide | Create balanced strategy |
| A10 | `guardrail_grounding` | Ratchet | Verify all numbers match source |
| A11 | `emit_text` | Bumblebee | Format human-readable report |
| A12 | `emit_json` | Bumblebee | Format machine-readable output |
| A13 | `write_memory_updates` | Teletraan-1 | Log session to memory/ |

## Dependency Graph
```
A01 → A02, A03, A04, A05 (parallel)
     ↓
    A06
     ↓
A07, A08, A09 (parallel)
     ↓
    A10
     ↓
A11, A12 (parallel)
     ↓
    A13
```
