# Demo: Full Replay

> Re-process from immutable raw JSONL.

## Flow

```
Original run: mock_price → 5 records → success
Replay job: re-read raw JSONL → re-validate → upsert
  → Creates NEW crawler_run (never modifies original)
  → Validation gate: pass
  → Idempotent upsert: no duplicates
  → ReplayJob status: success
```

## Example Output

```
1️⃣  Original pipeline run...
   Run ID: <uuid-original>
   Records: 5

2️⃣  Creating replay job...
   Replay Job ID: <uuid-replay>
   Source Run: <uuid-original>
   New Run: <uuid-new>

3️⃣  Replay result:
   Replay Status: success
   Records Replayed: 5
   New Run Status: success

4️⃣  Duplicate check:
   Total prices: 5
   ✅ No duplicates — upsert worked correctly
```

## What to Observe

- Replay creates a **new** `crawler_run` — original is untouched
- `replay_jobs` tracks source run → new run lineage
- Upsert: running replay multiple times never creates duplicates
- `config_override` can change validation rules during replay
