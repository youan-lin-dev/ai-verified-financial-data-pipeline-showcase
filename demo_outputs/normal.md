# Demo: Normal Pass

> Clean data flows through the full pipeline.

## Flow

```
MockPriceProvider → 5 AAPL records
  → Raw JSONL stored (SHA256 checksum)
  → Schema validation: no drift
  → Third-party validation: all pass
  → Transform → DB write
  → CrawlerRun status: success
```

## Example Output

```
1️⃣  Triggering normal pipeline run...
   Source: mock_price
   Run Status: success
   Records Total: 5
   Records Passed: 5
   ✅ Pipeline succeeded!

2️⃣  Querying prices...
   Total prices in DB: 5

3️⃣  Data lineage:
   Source: mock_price
   Raw File: <uuid>
   Validation Report: <uuid>
   Validation Status: pass
```

## What to Observe

- `run_status: success` — all records passed validation
- `records_passed: 5` — matches total
- `raw_file_id` — every price record links back to immutable raw source
- `validation_report_id` — proves data was cross-validated
