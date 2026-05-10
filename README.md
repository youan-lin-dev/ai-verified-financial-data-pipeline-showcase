# AI-Verified Financial Data Pipeline

> A production-grade financial data quality pipeline that acts as a firewall between raw market data and the production database.

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg)](https://fastapi.tiangolo.com/)
[![Tests](https://img.shields.io/badge/tests-280%20passed-brightgreen.svg)](#test-coverage)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED.svg)](#)

---

## The Problem

Financial data providers frequently change schemas, return incorrect values, or experience outages. Most pipelines blindly trust incoming data, leading to **silent data corruption** that can propagate to analytics, trading signals, and reporting systems.

## The Solution

A multi-layer defense system that:

1. **Detects schema drift** — automatically catches field renames, additions, and removals
2. **AI-assisted recovery** — uses LLM to suggest field mappings with confidence scoring
3. **Cross-validates accuracy** — compares data against independent reference sources
4. **Quarantines suspicious records** — blocked data is isolated, never dropped
5. **Replays safely** — re-processes from immutable raw data with full audit trail

## Architecture

```
Data Source → Raw JSONL → Schema Validation → Transform → Validation Gate → DB Write
                                  ↓                            ↓
                          AI Field Mapping            Quarantine Records
                                                           ↓
                                                     Replay Engine
```

### Layers

| Layer | Responsibility |
|-------|---------------|
| **API** | FastAPI endpoints with consistent `ApiResponse` envelope |
| **Pipeline** | Orchestrates data flow (sync + parallel modes) |
| **Providers** | Pluggable data sources (mock, CSV, yfinance) |
| **Validators** | Schema drift detection + third-party cross-validation |
| **Transformers** | Stateless field renaming, type conversion, hash computation |
| **Storage** | Raw JSONL files + `DBWriter` for all database operations |
| **Replay** | Re-process from immutable raw data with config overrides |
| **Calendar** | Market open/closed guard with pluggable provider |

## Core Flows

| Flow | Description |
|------|-------------|
| **Normal** | Fetch → validate → transform → cross-validate → DB write |
| **Schema Drift** | Detect renamed fields → AI suggests mapping → validate → write or quarantine |
| **Validation Blocked** | Cross-validation fails → record quarantined (zero DB writes) |
| **Replay** | Re-read raw JSONL → re-validate with config overrides → idempotent upsert |
| **Quarantine Replay** | Approve blocked records → replay creates new run → DB write |
| **Parallel Batch** | Multiple symbols with bounded concurrency, timing metrics, partial failure handling |
| **Market Guard** | Non-trading day detected → pipeline skipped with audit trail |

## Engineering Highlights

- **Schema contracts** — Versioned YAML definitions with automatic drift detection
- **AI-assisted recovery** — LLM field mapping with confidence scoring; low-confidence → quarantine
- **Validation gate** — No data enters production DB without cross-validation
- **Quarantine pattern** — Blocked records isolated with context, never dropped
- **Replay safety** — New `crawler_run` per replay; idempotent upsert prevents duplicates
- **Data lineage** — Every record traces to source run, raw file, validation report
- **Bounded concurrency** — `asyncio.Semaphore` for parallel batch processing
- **Provider adapters** — `BaseDataProvider` interface supports mock → CSV → real API
- **Market calendar guard** — Prevents execution on non-trading days; force_run override
- **Dual network guardrail** — Real providers require env var + request param
- **Mock-first testing** — 280 tests, zero external API calls, < 2s execution
- **Docker-first workflow** — Reviewers need only Docker + Make to run everything

## Demo Scenarios

The system includes **11 automated demo scenarios** covering all pipeline paths:

| Demo | What It Shows |
|------|--------------|
| Normal Pass | Clean data → full pipeline → DB write |
| Validation Blocked | Bad data → quarantine (zero writes) |
| Schema Drift (High) | AI recovers renamed fields (0.95 confidence) |
| Schema Drift (Low) | Low confidence → quarantine for human review |
| Full Replay | Re-process from raw JSONL → idempotent upsert |
| Quarantine Replay | Approve → replay → write to DB |
| Parallel Batch | 5 symbols, bounded concurrency, timing metrics |
| Public CSV Import | AAPL+MSFT CSV → full pipeline |
| Market Closed | Non-trading day → pipeline skipped |
| Market Force Run | Override market guard |
| YFinance Live | Optional real data (disabled by default) |

See [`demo_outputs/`](demo_outputs/) for example output of each scenario.

## API Documentation

The pipeline exposes a RESTful API with interactive documentation:

- **12 endpoints** across 6 resource groups
- **Swagger UI** with request/response examples for every scenario
- **Consistent `ApiResponse` envelope** for all endpoints
- **Typed error codes** for all failure scenarios

See [`docs/api_examples.md`](docs/api_examples.md) for curl examples and [`openapi/openapi.json`](openapi/openapi.json) for the full OpenAPI specification.

## Technical Decisions

Key design trade-offs are documented in [`docs/technical_decisions.md`](docs/technical_decisions.md), including:

- Why sync-first instead of async-first
- Why AI mapping doesn't bypass validation
- Why replay creates new runs instead of modifying originals
- Why mock providers are used for testing instead of integration tests

## Data Safety

- All data is **fabricated mock data** or from **public APIs** (yfinance)
- No company data, credentials, or internal infrastructure details
- No API keys or secrets committed to the repository
- `DEMO_MODE=true` works without any external dependencies
- See [`docs/safety_statement.md`](docs/safety_statement.md)

## Test Coverage

- **280 tests** covering all pipeline paths, API endpoints, replay, parallel batch, CSV import, market guard, timezone formatting, OpenAPI schema, and error scenarios
- Zero external API calls — all tests use mock providers
- < 2 seconds execution time

## Full Implementation

The complete source code — including application code, tests, Docker configuration, CI/CD, and database migrations — is maintained in a **private repository** and available for review upon request.

## Technology Stack

| Category | Technology |
|----------|-----------|
| Language | Python 3.11+ with type hints |
| Framework | FastAPI + Pydantic v2 |
| Database | PostgreSQL (Docker) / SQLite (tests) |
| ORM | SQLAlchemy 2.0 + Alembic migrations |
| Testing | pytest (280 tests, < 2s) |
| Linting | ruff (check + format) |
| Infrastructure | Docker Compose, Make |
| CI/CD | GitHub Actions (Python 3.11/3.12/3.13 matrix) |

---

*Built as a portfolio project demonstrating data engineering, backend development, AI integration, and system design skills.*
