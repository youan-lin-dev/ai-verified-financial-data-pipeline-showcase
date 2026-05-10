# Demo: Validation Blocked

> Bad data is quarantined, not written.

## Flow

```
MockPriceProvider → 5 records
  → Schema validation: no drift
  → Third-party validation: values mismatch!
  → Overall status: blocked
  → All records → quarantine_records
  → Zero records written to financial_prices
  → CrawlerRun status: partial_success
```

## Example Output

```
1️⃣  Triggering blocked validation...
   Run Status: partial_success
   Records Total: 5
   Records Failed: 5
   Error Code: VALUE_MISMATCH

2️⃣  Checking financial_prices...
   Prices in DB: 0
   ✅ Correct! Blocked data was NOT written.

3️⃣  Quarantine records:
   Total quarantined: 5
   Status: pending
   Reason: Value mismatch exceeds threshold
```

## What to Observe

- `records_passed: 0` — no data entered `financial_prices`
- `quarantine_records` created with full context:
  - `raw_record_data` — original data preserved
  - `quarantine_reason` — why it was blocked
  - `validation_report_id` — link to validation details
- Records are `pending` — can be approved and replayed later
