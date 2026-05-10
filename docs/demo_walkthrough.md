# Demo Walkthrough

> What each demo scenario demonstrates and what to observe in the output.

The pipeline includes **11 automated demo scenarios** that cover every major flow. Each demo runs entirely with mock data inside Docker — no external APIs, no network access required.

## Demo Scenarios

### 1. Normal Pass (`demo-normal`)

**Flow**: MockPriceProvider → 5 AAPL records → schema validation → cross-validation → DB write

**What to observe**:
- `run_status: success` — all records passed validation
- `records_passed: 5` — matches total
- `raw_file_id` — every price record links back to immutable raw source
- `validation_report_id` — proves data was cross-validated

### 2. Schema Drift — High Confidence (`demo-drift`)

**Flow**: MockDriftProvider sends `price_open` instead of `Open` → drift detected → AI maps fields with 0.95 confidence → validation pass → DB write

**What to observe**:
- Schema drift detected → AI mapping triggered (not a failure)
- `confidence: 0.95` (above 0.85 threshold) → auto-applied
- AI mapping is **recorded** but does NOT write directly to DB
- Data still passes through validation gate before write
- `ai_mapping_suggestion_id` links every record to its mapping

### 3. Schema Drift — Low Confidence (`demo-drift-low`)

**Flow**: AI maps fields with 0.50 confidence → below threshold → all records quarantined

**What to observe**:
- `status: needs_review` — requires human intervention
- All records go to quarantine, zero writes to `financial_prices`
- `metadata.next_step: human_review_required`

### 4. Validation Blocked (`demo-validation-blocked`)

**Flow**: 5 records → cross-validation fails → all records quarantined → zero DB writes

**What to observe**:
- `records_passed: 0` — no data entered `financial_prices`
- `quarantine_records` created with full context (raw data, reason, validation report)
- Records are `pending` — can be approved and replayed later

### 5. Full Replay (`demo-replay-full`)

**Flow**: Original run → replay job → re-read raw JSONL → re-validate → idempotent upsert

**What to observe**:
- Replay creates a **new** `crawler_run` — original is untouched
- `replay_jobs` tracks source run → new run lineage
- Running replay multiple times never creates duplicate records
- `config_override` can change validation rules during replay

### 6. Quarantine Replay (`demo-replay-quarantine`)

**Flow**: Blocked records → approve → replay → write to DB

**What to observe**:
- Only `approved` quarantine records are replayed
- Quarantine status updates to `replayed` after success
- New `crawler_run` created for audit trail

### 7. Parallel Batch (`demo-parallel`)

**Flow**: 5 symbols (AAPL, MSFT, NVDA, TSLA, META) → bounded concurrency (max 3) → 25 total records

**What to observe**:
- `fetch_ms` is much less than 5× per-symbol latency (concurrency works)
- `max_concurrency: 3` — bounded, not unlimited parallel requests
- Each step has timing metrics for performance visibility
- All 25 records pass validation and write to DB

### 8. Public CSV Import (`demo-public-csv`)

**Flow**: Read AAPL + MSFT CSV files → full pipeline → DB write

**What to observe**:
- CSV path validation (only `sample_data/` and `data/imports/` allowed)
- Same pipeline flow as API-triggered runs

### 9. Market Closed (`demo-market-closed`)

**Flow**: Saturday (2025-01-11) → market closed → pipeline skipped → zero side effects

**What to observe**:
- `run_status: skipped` — not `failed`, because this is expected behavior
- `records_total: 0` — no data was even fetched
- `error_code: RUN_SKIPPED_MARKET_CLOSED` — typed, queryable
- The pipeline still creates a `crawler_run` record for audit purposes

### 10. Market Force Run (`demo-market-force-run`)

**Flow**: Market closed + `force_run=true` → pipeline runs → `metadata.market_guard_overridden: true`

### 11. YFinance Live (`demo-yfinance-live`)

**Flow**: Real yfinance data (optional, disabled by default)

**What to observe**:
- Skips gracefully if `ALLOW_REAL_PROVIDER=false` (default)
- Requires both env var AND request param to enable — dual guardrail

## Key Observations Across All Demos

| Field | Where | Significance |
|-------|-------|-------------|
| `run_id` | Every response | Unique, traceable pipeline execution |
| `raw_file_id` | Price records | Links to immutable raw JSONL source |
| `validation_report_id` | Price records | Proves cross-validation occurred |
| `validation_status` | Price records | pass / warning / no_reference |
| `error_code` | Failed/skipped runs | Typed enum, queryable |
| `metadata` | Run details | Timing, market guard, AI mapping info |
