# API Examples

> Request/response examples for the pipeline's REST API.

## Available Sources

| Source | Description | Requires Network |
|--------|-------------|-----------------|
| `mock_price` | Mock OHLCV data (deterministic, fast) | No |
| `mock_drift` | Mock data with renamed fields (schema drift demo) | No |
| `public_csv_price` | Import OHLCV from local CSV files | No |
| `yfinance_price` | Real Yahoo Finance data (optional, disabled by default) | Yes |

## POST /crawler-runs — Request Examples

### Normal Pipeline

```json
{
  "source_name": "mock_price",
  "params": {
    "symbol": "AAPL",
    "validation_scenario": "pass"
  }
}
```

### Validation Blocked → Quarantine

```json
{
  "source_name": "mock_price",
  "params": {
    "symbol": "AAPL",
    "validation_scenario": "blocked"
  }
}
```

### Schema Drift → AI Mapping

```json
{
  "source_name": "mock_drift",
  "params": {
    "symbol": "AAPL",
    "ai_scenario": "high_confidence",
    "validation_scenario": "pass"
  }
}
```

### Parallel Batch (5 Symbols)

```json
{
  "source_name": "mock_price",
  "params": {
    "execution_mode": "parallel",
    "symbols": ["AAPL", "MSFT", "NVDA", "TSLA", "META"],
    "max_concurrency": 3,
    "validation_scenario": "pass"
  }
}
```

### Market Closed → Skip

```json
{
  "source_name": "mock_price",
  "params": {
    "symbol": "AAPL",
    "market": "US",
    "as_of_date": "2025-01-11",
    "skip_if_market_closed": true
  }
}
```

### Market Closed → Force Run Override

```json
{
  "source_name": "mock_price",
  "params": {
    "symbol": "AAPL",
    "market": "US",
    "as_of_date": "2025-01-11",
    "skip_if_market_closed": true,
    "force_run": true,
    "validation_scenario": "pass"
  }
}
```

### Public CSV Import

```json
{
  "source_name": "public_csv_price",
  "params": {
    "file_path": "sample_data/public_prices/aapl_prices.csv",
    "validation_scenario": "pass"
  }
}
```

### YFinance Live (disabled by default)

```json
{
  "source_name": "yfinance_price",
  "params": {
    "symbols": ["AAPL"],
    "start_date": "2025-01-06",
    "end_date": "2025-01-10",
    "interval": "1d",
    "allow_real_network": false
  }
}
```

## Response Format

All endpoints return the standard `ApiResponse` envelope:

```json
{
  "status": "success",
  "data": { ... },
  "meta": { "total": 5, "limit": 20, "offset": 0 }
}
```

### Common Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `run_id` | UUID | Unique crawler run identifier |
| `source_name` | string | Data source used |
| `run_status` | string | `success`, `partial_success`, `failed`, `skipped` |
| `records_total` | int | Total records fetched |
| `records_passed` | int | Records that passed validation |
| `records_failed` | int | Records quarantined |
| `error_code` | string? | Typed error code if applicable |

### Timezone Notes

- **System timestamps** (`started_at`, `completed_at`, `created_at`) are displayed in `Asia/Taipei` (+08:00) by default.
- **Market trading dates** (`date`, `as_of_date`) represent the trading calendar date and are **not** shifted.

## Error Codes

| Error Code | When It Occurs |
|------------|---------------|
| `SCHEMA_DRIFT` | Source fields don't match the schema contract |
| `AI_MAPPING_LOW_CONFIDENCE` | AI field mapping has < 0.85 confidence |
| `VALUE_MISMATCH` | Cross-validation exceeds tolerance threshold |
| `BATCH_PARTIAL_FAILURE` | Some symbols in parallel batch failed |
| `INVALID_IMPORT_PATH` | CSV file path is invalid or outside allowed dirs |
| `CSV_FILE_NOT_FOUND` | CSV file does not exist |
| `EXTERNAL_PROVIDER_NOT_CONFIGURED` | Real provider disabled |
| `RUN_SKIPPED_MARKET_CLOSED` | Market closed, pipeline skipped |

### HTTP vs Business Errors

- **400 Bad Request**: Invalid source_name, invalid parallel params
- **404 Not Found**: Resource not found
- **200 with error_code**: Business-level outcome (skipped, blocked, provider error) — not HTTP errors
