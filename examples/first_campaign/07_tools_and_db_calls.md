# 07 Tools & DB Calls (Sanitized)

## Tools Called

| Tool | Signature | Owner |
|------|-----------|-------|
| `get_price_series` | `(ticker, start, end) → OHLCV[]` | Wheeljack |
| `get_financials` | `(ticker, year_range) → Financials` | Wheeljack |
| `get_chip_flows` | `(ticker, window) → ChipData` | Wheeljack |
| `get_valuation` | `(ticker) → ValuationMetrics` | Wheeljack |

## DB Function Calls

| Function | Purpose |
|----------|---------|
| `query_historical_prices(...)` | Fetch price data |
| `query_fundamentals(...)` | Fetch financial statements |
| `upsert_memory_event(...)` | Write to Teletraan-1 memory |
| `write_report_artifact(...)` | Save output to storage |

## Security Notes (per `docs/Application_Security_Guide_v1.0.md`)
- All queries use parameterized statements
- No user identifiers in logs
- Secrets removed from trace output
- Call signatures and timing preserved for debugging
