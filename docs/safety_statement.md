# Data Safety Statement

> This document describes the data safety measures for this portfolio project.

## Summary

This repository is a **portfolio showcase** for a financial data quality pipeline. It contains **no proprietary, confidential, or company-specific data**.

## Guarantees

### No Company Data

- All data used in this project is **fabricated mock data** or sourced from **public APIs** (Yahoo Finance via `yfinance`).
- No proprietary schemas, field names, or data formats from any employer or client.
- No internal system names, domain names, or infrastructure references.

### No API Keys or Secrets

- No API keys, tokens, passwords, or credentials are committed to this repository.
- The `.env` file is gitignored; `.env.example` contains only empty placeholders.
- `DEMO_MODE=true` allows the full demo to run without any external credentials.

### No Private Infrastructure Details

- No internal URLs, IP addresses, hostnames, or webhook endpoints.
- No references to private cloud resources, VPCs, or internal services.
- Docker Compose configuration uses only local networking.

### Mock-First Design

- All 280 tests use **mock providers** — zero real API calls during testing.
- `ALLOW_REAL_PROVIDER=false` is the default; real network access requires explicit opt-in.
- Dual guardrail: both environment variable AND request parameter must be set to enable real providers.

### CI Safety

- GitHub Actions CI runs with `ALLOW_REAL_PROVIDER=false` to prevent accidental network calls.
- All test data is deterministic and reproducible.

## Full Source Availability

The complete implementation — including application code, tests, Docker configuration, CI/CD pipelines, and database migrations — is maintained in a **private repository**.

Access is available upon request for interview or code review purposes.

## Disclaimer

This project was built entirely as a personal portfolio project on personal time and equipment. It does not contain or derive from any employer's proprietary code, data, or systems.
