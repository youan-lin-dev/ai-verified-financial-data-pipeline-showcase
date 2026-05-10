# Technical Decisions

> Key design trade-offs and their rationale.

## Architecture Trade-offs

| Decision | Alternative | Why I Chose This |
|----------|-------------|-----------------|
| Sync MVP first, then async | Start with async everywhere | Simpler to debug, test, and demo; async added later as enhancement |
| Mock-first testing | Integration tests with real APIs | CI stability; tests run in < 2s with no network dependency |
| AI mapping → validation (not direct write) | Trust high-confidence mappings | Safety: even 95% confidence can be wrong on financial data |
| Replay creates new run | Modify original run | Immutable audit trail; can compare original vs replay |
| yfinance is optional | Always-on real provider | Portfolio reviewers shouldn't need network access to evaluate |
| SQLite for tests, PostgreSQL for Docker | Single DB for both | Faster CI; upsert abstraction handles both dialects |
| Local filesystem (not S3/MinIO) | Cloud storage from day 1 | Reduces initial complexity; `BaseRawStorage` interface supports future S3 |
| Mock market calendar | Real exchange-calendars API | No external dependency for demo; pluggable interface supports upgrade |

## Architecture Decision Records

### ADR-0001: Use Synchronous MVP Pipeline

The pipeline uses synchronous execution for the core flow (fetch → validate → write). This makes the code easier to debug, test, and understand. Async parallel mode (`asyncio.Semaphore`) was added later as an optimization for batch processing, without changing the core pipeline logic.

### ADR-0002: AI Mapping Is Not Final Validation

Even when the AI suggests a field mapping with high confidence (e.g., 0.95), the data still passes through the validation gate before being written to the database. This is a conscious safety decision — financial data accuracy matters more than processing speed. Low-confidence mappings go to quarantine for human review.

### ADR-0003: Raw JSONL Files Are Immutable

Raw data is written once as JSONL files with SHA256 checksums and never modified. This ensures:
- Replay can always re-process from the original source data
- Audit trail is complete — original data is preserved
- Debugging is easier — you can always see what the provider returned

### ADR-0004: Replay Creates New Run

Replay creates a brand new `crawler_run` record and never modifies the original. This preserves the full history and allows comparison between original and replay results. The replay job tracks lineage: `original_run_id → new_run_id`.

### ADR-0005: Validation Gate Before DB Write

All data must pass through the validation gate before entering `financial_prices`. There are no shortcuts:
- `pass` / `warning` / `no_reference` → write to DB
- `blocked` → quarantine (zero writes)
- AI mapping `auto_suggested` does NOT bypass validation

## Scaling Path

The MVP is designed to evolve without rewriting core logic:

| Current | Future |
|---------|--------|
| `asyncio` parallel fetch | Redis + RQ/arq worker queue |
| Local JSONL storage | S3/MinIO with `BaseRawStorage` interface |
| In-process pipeline | ECS/Fargate workers with auto-scaling |
| Mock AI provider | Gemini/OpenAI via config swap |
| Mock calendar | `exchange-calendars` API |
| SQLAlchemy ORM upsert | Raw SQL `INSERT ON CONFLICT` for throughput |
| Per-record validation | Batch validation with cached reference data |
