# Architecture Overview

> System architecture, data flow, and design principles.

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          FastAPI Layer                          │
│  POST /crawler-runs  GET /market-data  POST /replay-jobs  ...  │
└────────────────────────────┬────────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                     Pipeline Orchestrator                       │
│         sync mode / parallel mode (asyncio.Semaphore)           │
└──────┬─────────┬──────────┬──────────┬──────────┬──────────────┘
       │         │          │          │          │
┌──────▼──┐ ┌───▼────┐ ┌───▼────┐ ┌───▼────┐ ┌───▼─────┐
│Provider │ │  Raw   │ │Schema  │ │Validate│ │  DB     │
│ Adapter │ │Storage │ │ Check  │ │  Gate  │ │ Writer  │
│(pluggable)│ │(JSONL) │ │+ AI Map│ │(cross) │ │(upsert) │
└─────────┘ └────────┘ └────────┘ └────┬───┘ └─────────┘
                                       │
                              ┌────────▼────────┐
                              │   Quarantine    │
                              │   + Replay      │
                              └─────────────────┘
```

## Data Flow: Normal Pipeline

```
MockPriceProvider
  │
  ├── fetch() → raw records
  │
  ▼
LocalRawStorage
  │
  ├── write_jsonl() → JSONL file + SHA256 checksum
  │
  ▼
SchemaValidator
  │
  ├── check_drift() → no drift detected ✅
  │
  ▼
PriceTransformer
  │
  ├── transform() → renamed fields, types, lineage hash
  │
  ▼
ValidationProvider (Validation Gate)
  │
  ├── validate_records() → ValidationReportResult
  │   ├── PASS → write to DB ✅
  │   ├── WARNING → write to DB (flagged) ⚠️
  │   └── BLOCKED → quarantine ❌ (NO write to financial_prices)
  │
  ▼
CrawlerRun.status = success
```

## Data Flow: Schema Drift → AI Recovery

```
MockDriftProvider (renamed headers)
  │
  ├── fetch() → raw records with drifted field names
  │
  ▼
SchemaValidator
  │
  ├── check_drift() → DRIFT DETECTED ⚠️
  │
  ▼
AI Mapping Provider
  │
  ├── suggest_mapping() → MappingSuggestion
  │   ├── High confidence (≥ 0.85) → auto-apply mapping
  │   └── Low confidence (< 0.85) → quarantine for review
  │
  ▼
Validation Gate → DB Write or Quarantine
```

## Data Flow: Replay

```
POST /replay-jobs { replay_type: "full" }
  │
  ▼
ReplayEngine
  │
  ├── Find original_run → raw_files → read raw JSONL
  ├── Create NEW crawler_run (never modify original)
  ├── Schema validation / AI mapping (if drift)
  ├── Validation gate (with config_override)
  │   ├── PASS → upsert financial_prices ✅
  │   └── BLOCKED → quarantine ❌
  │
  ▼
No duplicate records (upsert on symbol+date+source_name)
```

## Data Flow: Market Guard

```
POST /crawler-runs
  │
  ├── skip_if_market_closed = true?
  │   ├── MarketCalendarProvider checks date
  │   ├── CLOSED + force_run=false
  │   │   → CrawlerRun(status=skipped, error_code=RUN_SKIPPED_MARKET_CLOSED)
  │   │   → No data fetched, no JSONL, no validation, no DB write
  │   └── CLOSED + force_run=true
  │       → metadata: {market_guard_overridden: true}
  │       → pipeline runs normally
  │
  └── skip_if_market_closed = false → pipeline runs normally
```

## Database Tables

| Table | Purpose |
|-------|---------|
| `crawler_runs` | Pipeline execution history and status |
| `raw_files` | Raw JSONL file tracking with checksums |
| `financial_prices` | Validated price data with full lineage |
| `ai_mapping_suggestions` | AI field mapping suggestions and review status |
| `validation_reports` | Third-party validation results |
| `quarantine_records` | Failed/blocked records for review |
| `replay_jobs` | Replay execution tracking and lineage |

## Lineage Tracking

Every `financial_prices` record carries:

| Field | Purpose |
|-------|---------|
| `run_id` | Which pipeline run produced it |
| `raw_file_id` | Which raw JSONL file it came from |
| `validation_report_id` | Which validation report approved it |
| `ai_mapping_suggestion_id` | Which AI mapping was applied (nullable) |
| `raw_record_hash` | SHA256 of the original raw record |
| `contract_version` | Schema contract version used |
| `validation_status` | pass / warning / no_reference |

## Key Design Principles

> **All data must pass through the Validation Gate before entering `financial_prices`.**

> **AI mapping results NEVER write directly to the production database.** Even high-confidence mappings must pass through third-party validation first.

> **Blocked data is quarantined, never written to `financial_prices`.**

> **Replay creates a NEW crawler_run — never overwrites the original.**

> **Raw JSONL files are immutable — never modified after write.**

## Quarantine Lifecycle

```
pending → approved → replayed
       → rejected
```

- **pending**: Data failed validation, awaiting human review
- **approved**: Human approved for replay
- **rejected**: Human rejected, archived
- **replayed**: Successfully re-processed via replay engine
