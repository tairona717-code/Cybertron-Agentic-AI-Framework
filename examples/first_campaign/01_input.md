# 01 Input (Anonymized)

## User Intent
- Goal: Input a stock ticker, generate three strategies (Value / Momentum / Balanced)
- Risk preference: Conservative / Balanced / Aggressive (pick one)
- Period: 1 year / 3 years / 5 years (optional)

## Constraints
- No fabricated data allowed
- Must be backtestable (entry/exit/SL/TP fully quantified)
- Must list `data_used` (sources and fields)

## Example Request
```
[TRACK_ID] TRACK-20251217-001
[FROM] Human (Optimus Prime)
[TO] Prowl
[DIRECTIVE] GENERATE_STRATEGY
[PAYLOAD]
  ticker: XXXX
  risk_profile: balanced
  period: 1y
```
