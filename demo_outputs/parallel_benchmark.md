# Demo: Parallel Batch

> 5 symbols with bounded concurrency.

## Flow

```
AsyncMockPriceProvider → AAPL, MSFT, NVDA, TSLA, META
  → Bounded concurrency: max 3 simultaneous
  → Simulated latency per symbol
  → 25 records total (5 per symbol)
  → Schema validation → Transform → Validation → DB write
  → Timing metrics recorded
```

## Example Output

```
1️⃣  Parallel pipeline run...
   Symbols: [AAPL, MSFT, NVDA, TSLA, META]
   Max Concurrency: 3
   Run Status: success
   Records Total: 25
   Records Passed: 25

2️⃣  Timing metrics:
   fetch_ms: 172.3    ← parallel fetch (not 5x sequential)
   raw_storage_ms: 1.2
   schema_validation_ms: 0.3
   transform_ms: 0.8
   validation_ms: 0.5
   db_write_ms: 3.1
   total_ms: 185.4

3️⃣  Symbol results:
   Symbols succeeded: 5
   Symbols failed: 0
```

## What to Observe

- `fetch_ms` is much less than 5 × per-symbol latency (concurrency works)
- `max_concurrency: 3` — bounded, not unlimited parallel requests
- Each step has timing metrics for performance visibility
- All 25 records pass validation and write to DB
