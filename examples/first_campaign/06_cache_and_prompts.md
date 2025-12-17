# 06 Bullet Prompt & Input Cache

## Bullet System Prompt Policy

### Fixed (per agent role)
- Role boundaries (from `agents/roles/*.md`)
- Forbidden actions (from `ALLSPARK.md`)
- Output schema requirements
- Data citation rules

### Variable (per request)
- Current ticker / period / risk_profile
- Context from previous steps
- Specific constraints from user

## Input Cache

### Cache Key Generation
```
cache_key = hash(
  ticker +
  period +
  feature_set_version +
  prompt_version +
  data_snapshot_date
)
```

### Cache Policy
| Item | Cached | TTL |
|------|--------|-----|
| Normalized input | Yes | Session |
| Fetched datasets fingerprint | Yes | 24h |
| Computed feature summary | Yes | 24h |
| Final output (deterministic mode) | Optional | 1h |

### Cache Hit Behavior
- **Hit**: Skip fetch/compute, use cached result
- **Miss**: Execute full pipeline, update cache
- **Invalidation**: Manual or TTL expiry
