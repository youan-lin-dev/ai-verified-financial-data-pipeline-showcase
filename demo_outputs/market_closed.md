# Demo: Market Closed Guard

> Non-trading day skips pipeline with zero side effects.

## Flow

```
POST /crawler-runs
  → params.skip_if_market_closed = true
  → MarketCalendarProvider checks date
  → Saturday / holiday → market closed!
  → CrawlerRun(status=skipped)
  → No data fetched
  → No JSONL written
  → No validation report
  → No financial_prices written
  → Audit trail preserved in metadata
```

## Example Output

```
1️⃣  Saturday (2025-01-11)
   Run Status: skipped
   Error Code: RUN_SKIPPED_MARKET_CLOSED
   Records Total: 0
   Market: US
   Market Open: False
   Skip Reason: market_closed
   Closed Reason: Weekend (Saturday)
   ✅ No data written when market is closed.

2️⃣  Independence Day (2025-07-04)
   Run Status: skipped
   Closed Reason: Holiday: Independence Day

3️⃣  Trading day (2025-01-06, Monday)
   Run Status: success
   Records Total: 5
   ✅ Market open → pipeline executed normally.
```

## What to Observe

- `run_status: skipped` — not `failed`, because this is expected behavior
- `records_total: 0` — no data was even fetched
- `error_code: RUN_SKIPPED_MARKET_CLOSED` — typed, queryable
- `metadata.skip_reason` — for audit trail
- `metadata.calendar_source: mock` — shows which calendar was used
- The pipeline still creates a `crawler_run` record for audit purposes
- `force_run=true` can override this guard
