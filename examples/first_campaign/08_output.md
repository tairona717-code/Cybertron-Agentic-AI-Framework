# 08 Output

## Text Output (Excerpt)

```markdown
## Strategy Report for XXXX (2025-12-17)

### Value Strategy
- **Entry**: When P/E < 15 and dividend yield > 3%
- **Exit**: When P/E > 25 or price drops 15% from peak
- **Stop Loss**: -10%
- **Take Profit**: +30%
- **Logic**: Undervalued based on historical P/E range
- **Risk**: Sector rotation may delay value realization

### Momentum Strategy
- **Entry**: When RSI crosses above 50 and MACD histogram turns positive
- **Exit**: When RSI > 80 or MACD crosses below signal
- **Stop Loss**: -8%
- **Take Profit**: +20%
- **Logic**: Trend continuation after consolidation
- **Risk**: False breakouts in choppy markets

### Balanced Strategy
- **Entry**: Combination of value metrics + momentum confirmation
- **Exit**: Either value or momentum exit triggers
- **Stop Loss**: -9%
- **Take Profit**: +25%
- **Logic**: Reduce false signals by requiring dual confirmation
- **Risk**: May miss fast-moving opportunities

### Data Used
- Price series: 2024-12-17 to 2025-12-17
- Financials: FY2023, FY2024
- Chip flows: Last 60 trading days
```

## JSON Output (Schema)

```json
{
  "ticker": "XXXX",
  "as_of": "2025-12-17",
  "strategies": [
    {
      "strategy_name": "Value",
      "entry": "P/E < 15 AND dividend_yield > 3%",
      "exit": "P/E > 25 OR drawdown > 15%",
      "stop_loss": "-10%",
      "take_profit": "+30%",
      "logic": "Undervalued based on historical P/E range",
      "risk": "Sector rotation delay",
      "data_used": ["price_series", "financials", "valuation"]
    },
    {
      "strategy_name": "Momentum",
      "entry": "RSI > 50 AND MACD_hist > 0",
      "exit": "RSI > 80 OR MACD < signal",
      "stop_loss": "-8%",
      "take_profit": "+20%",
      "logic": "Trend continuation",
      "risk": "False breakouts",
      "data_used": ["price_series", "technical_indicators"]
    },
    {
      "strategy_name": "Balanced",
      "entry": "value_trigger AND momentum_trigger",
      "exit": "value_exit OR momentum_exit",
      "stop_loss": "-9%",
      "take_profit": "+25%",
      "logic": "Dual confirmation reduces false signals",
      "risk": "Missed fast opportunities",
      "data_used": ["price_series", "financials", "valuation", "technical_indicators"]
    }
  ],
  "metadata": {
    "generated_by": "Cybertron STRATGEN_V1",
    "track_id": "TRACK-20251217-001",
    "runtime_ms": 3200
  }
}
```
