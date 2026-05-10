# Project Summary

> A concise overview for portfolio showcase and resume reference.

## Purpose

This project demonstrates a **production-grade financial data quality pipeline** that acts as a firewall between raw market data and the production database.

**Problem**: Financial data providers frequently change schemas, return incorrect values, or experience outages. Most pipelines blindly trust incoming data, leading to silent data corruption.

**Solution**: A multi-layer defense system that detects schema drift, uses AI to recover field mappings, cross-validates data accuracy against independent sources, and quarantines suspicious records — with full audit trail and safe replay capability.

## Architecture

```
Data Source → Raw JSONL → Schema Validation → Transform → Validation Gate → DB Write
                                  ↓                            ↓
                          AI Field Mapping            Quarantine Records
                                                           ↓
                                                     Replay Engine
```

**Layers**:
- **API** — FastAPI endpoints with consistent `ApiResponse` envelope
- **Pipeline** — Orchestrates data flow (sync + parallel modes)
- **Providers** — Pluggable data sources (mock, CSV, yfinance)
- **Validators** — Schema drift detection + third-party cross-validation
- **Transformers** — Stateless field renaming, type conversion, hash computation
- **Storage** — Raw JSONL files + `DBWriter` for all database operations
- **Replay** — Re-process from immutable raw data with config overrides
- **Calendar** — Market open/closed guard with pluggable provider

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

## Key Engineering Highlights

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

## What Is Intentionally Not Included

| Item | Reason |
|------|--------|
| Redis / Celery / async workers | MVP focuses on pipeline logic; architecture supports future upgrade |
| S3 / MinIO | Local filesystem with `BaseRawStorage` interface; ready for cloud storage |
| Real AI provider (Gemini/OpenAI) | `MockAIProvider` demonstrates the pattern; real LLM is a config swap |
| Frontend dashboard | Backend-focused portfolio; API is complete with Swagger UI |
| Distributed processing | `asyncio`-based parallelism demonstrates the pattern |
| Production deployment scripts | Docker Compose for local; production deployment is infrastructure-dependent |

## Data Safety Statement

- **No company data** — All data is fabricated mock data or public APIs (yfinance)
- **No secrets** — `.env` is gitignored; `.env.example` has empty placeholders
- **No real API dependency** — `DEMO_MODE=true` works without any API keys
- **Dual guardrail** — Real providers require both env var AND request param
- **CI safety** — `ALLOW_REAL_PROVIDER=false` in GitHub Actions prevents accidental network calls
