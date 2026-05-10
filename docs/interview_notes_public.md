# Interview Notes (Public)

> Talking points for discussing this project in backend / data engineering interviews.

## Project Pitch (60 seconds)

> "I built a production-style financial data quality pipeline that acts as a firewall between raw market data and the production database.
>
> Data providers frequently change their schema — renaming fields, adding columns — which breaks downstream systems. My pipeline detects this automatically, uses AI to suggest field mappings, then cross-validates data accuracy against independent reference sources before allowing any write.
>
> If data fails validation, it goes to quarantine instead of being dropped. Once corrections are made, a replay engine re-processes the original raw data and writes it to the database idempotently — no duplicates, full audit trail.
>
> The system handles multiple data sources in parallel with bounded concurrency, supports pluggable providers including real market data from yfinance, and has 280 tests with zero external API dependencies. It's Docker-composable, fully documented, and CI-integrated."

## Technical Highlights

1. **Schema drift detection** — YAML contracts define expected data shapes; automatic drift detection catches field renames/removals
2. **AI-assisted mapping** — LLM suggests field mappings with confidence scores; low-confidence suggestions go to quarantine for human review
3. **Validation gate** — Third-party cross-validation before any database write; configurable tolerance thresholds
4. **Quarantine pattern** — Blocked records isolated with full context (raw data, validation reason, source run)
5. **Replay engine** — Re-process from immutable raw JSONL with config overrides; creates new runs (never overwrites original)
6. **Idempotent upsert** — Replay never creates duplicate records; safe to re-run
7. **Bounded concurrency** — `asyncio.Semaphore` limits parallel fetches; partial failure handling
8. **Provider adapter pattern** — `BaseDataProvider` interface → mock, CSV, yfinance; async variant for parallel
9. **Dual network guardrail** — Real providers require both env var AND request param to execute
10. **Data lineage** — Every record tracks source run, raw file, validation report, AI mapping
11. **Mock-first testing** — 280 tests, zero real API calls, < 2s execution
12. **Market calendar guard** — Non-trading day detection with skip/force_run, pluggable calendar provider

## Common Interview Questions

### "Why not use Redis / Celery for async?"

> The portfolio MVP focuses on demonstrating the core data quality flow. The current implementation uses Python's `asyncio` with bounded concurrency — this handles the local batch processing use case well.
>
> For production scale, the architecture is designed to evolve: `POST /crawler-runs` becomes an enqueue operation, a worker executes the pipeline, and the API polls for completion. The pipeline logic itself doesn't change — only the orchestration layer wraps it.

### "How would you scale this?"

> **Queue layer:** Redis + RQ/arq for job management.
>
> **Compute:** ECS/Fargate workers that auto-scale based on queue depth.
>
> **Provider-specific:** Per-provider rate limiters, circuit breakers for failing providers.
>
> **Database:** PostgreSQL `INSERT ON CONFLICT` with raw SQL; chunked commits; `COPY FROM` for large imports.
>
> **Validation:** Batch validation calls instead of per-record; cache reference data.
>
> **Monitoring:** Prometheus metrics for pipeline latency and throughput; structured logging with correlation IDs.

### "Why YAML contracts instead of Pydantic/JSON Schema?"

> YAML contracts are human-readable and version-controlled alongside the code. They define both the expected schema AND drift detection rules. Pydantic is used at the API layer for request/response validation, but schema contracts serve a different purpose: they're the source of truth for what incoming data *should* look like, not what the API accepts.

### "How do you ensure data safety?"

> Three layers:
> 1. **No company data** — all data is fabricated mock data or public APIs.
> 2. **Secrets never committed** — `.env` is gitignored; `.env.example` has empty placeholders.
> 3. **`DEMO_MODE=true`** works without any API keys — reviewers can clone and run immediately.
> 4. **Dual guardrail** for real providers — both env var and request param required.

## Resume Bullets

- Designed and built a **production-style financial data quality pipeline** with schema drift detection, AI-assisted field mapping, and third-party cross-validation before database writes
- Implemented a **quarantine and replay system** enabling safe re-processing of failed data batches with idempotent upsert — eliminating duplicate records and preserving full data lineage
- Built **async/parallel batch processing** with bounded concurrency (`asyncio.Semaphore`), achieving configurable throughput for multi-symbol market data ingestion
- Developed a **pluggable provider adapter pattern** supporting mock, CSV import, and optional real-network providers with dual network guardrails for CI safety
- Created **schema contract system** using versioned YAML definitions with automatic drift detection, enabling AI-powered recovery from data source format changes
- Achieved **280 test coverage** with mock-first strategy — zero external API dependencies, < 2s test execution, and GitHub Actions CI integration
- Designed **validation gate architecture** preventing any unverified data from reaching the production database — blocked records quarantined with full context for human review
