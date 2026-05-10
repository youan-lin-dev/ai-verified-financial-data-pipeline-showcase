# Demo: Schema Drift (High Confidence)

> AI recovers from renamed fields automatically.

## Flow

```
MockDriftProvider → sends "price_open" instead of "Open"
  → Schema validation: drift detected!
  → AI mapping: high confidence (0.95)
  → Apply mapping → standard headers restored
  → Validation gate: pass
  → Transform → DB write
  → CrawlerRun status: success
```

## Example Output

```
1️⃣  Triggering drift pipeline...
   Source: mock_drift
   Run Status: success
   ✅ High confidence + validation pass → records written

2️⃣  AI Mapping Suggestion:
   Mapping ID: <uuid>
   Confidence: 0.95
   Status: auto_suggested
   Mapping: {"price_open": "Open", "price_high": "High", ...}

3️⃣  Data lineage:
   ai_mapping_suggestion_id: <uuid>
   validation_status: pass
```

## What to Observe

- Schema drift detected → AI mapping triggered (not a failure)
- `confidence: 0.95` (above 0.85 threshold) → auto-applied
- AI mapping is **recorded** but does NOT write directly to DB
- Data still passes through validation gate before write
- `ai_mapping_suggestion_id` links every record to its mapping
