# 10 E2E Test

## Test Case: STRATGEN_V1 Happy Path

### Given
```yaml
ticker: XXXX  # or anonymized test ticker
period: 1y
risk_profile: balanced
```

### Expected
- [ ] 3 strategies exist in output
- [ ] Each strategy has: `entry`, `exit`, `stop_loss`, `take_profit`
- [ ] `data_used` is non-empty for each strategy
- [ ] No hallucinated numbers (all values traceable to fetched datasets)
- [ ] Runtime < 10s (or your SLA)
- [ ] JSON output validates against schema
- [ ] Memory updates written to `memory/sessions/`

### Verification Script
```python
def test_stratgen_v1_happy_path():
    result = run_pipeline(
        pipeline="STRATGEN_V1",
        ticker="XXXX",
        period="1y",
        risk_profile="balanced"
    )
    
    assert result.status == "SUCCESS"
    assert len(result.strategies) == 3
    
    for strategy in result.strategies:
        assert strategy.entry is not None
        assert strategy.exit is not None
        assert strategy.stop_loss is not None
        assert strategy.take_profit is not None
        assert len(strategy.data_used) > 0
    
    assert result.runtime_ms < 10000
    assert validate_json_schema(result.json_output)
    assert memory_session_exists(result.track_id)
```

### Edge Cases to Test
- [ ] Invalid ticker format → Should return `REJECTED`
- [ ] Missing data source → Should trigger fallback pipeline
- [ ] Timeout → Should return partial result with `BLOCKED` status
