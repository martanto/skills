# Scheduling

Choose one mechanism per task.

| Requirement | Implementation |
|---|---|
| Fixed maintenance tasks (cleanup, backups, scans at known times) | arq `cron_jobs`, configured from settings |
| User-managed or data-defined schedules | Database schedule records and a separate scheduler process |

## Settings-based daily schedules (fixed tasks)

The reference app already defines daily UTC times as settings; an empty string disables the schedule:

```python
schedule_scan: str = ""       # "HH:MM" UTC or empty
schedule_cleanup: str = ""
schedule_backup: str = ""
# validator: len == 5, value[2] == ":", time.fromisoformat(value)
```

Map each non-empty value to `arq.cron(run_job_for("cleanup"), hour=..., minute=...)` in `WorkerSettings.cron_jobs`. Cron jobs should submit a normal job through the job service (so history, retries, and idempotency apply) rather than doing the work inline. Use a deterministic occurrence ID (for example `cleanup:2026-10-26`) as the idempotency key so duplicate cron firings collapse.

## Database schedules (user-managed)

Persist: job type, parameters, cron expression, timezone, enabled flag, `next_run_at`, `last_run_at`. Store timestamps in UTC and interpret cron in the schedule's explicit timezone.

```text
Read due schedules (enabled and next_run_at <= now)
  → atomically claim the occurrence
  → persist job + outbox record (idempotency key = (schedule_id, scheduled_for))
  → advance next_run_at
  → dispatcher enqueues the arq job
  → worker executes the handler
```

- A unique constraint on `(schedule_id, scheduled_for)` makes claiming safe if two schedulers race.
- Claim and advance in one short transaction. MySQL 8+: `FOR UPDATE SKIP LOCKED`; SQLite: short serialized write transaction.
- Define the missed-run policy per schedule type: **skip** (run only the next occurrence), **combine** (one catch-up run), or **replay** (every missed occurrence, capped).
- The scheduler is its own process (`entrypoints/scheduler/main.py`) and calls the application schedule service. Never start it inside FastAPI lifespan: each API process would run its own copy.
- CLI parity: `schedules list|create|enable|disable` use the same service and authorization (`schedules:manage`).

## Verification

- Two schedulers running at once create one job per occurrence.
- A restart after downtime follows the stated missed-run policy.
- Disabling a schedule stops future occurrences without deleting history.
- DST changes do not shift UTC `next_run_at` incorrectly (test with an explicit timezone).
