---
name: fastapi-jobs-outbox
description: "Use when adding or reviewing background jobs in a layered FastAPI backend: arq workers on Redis, durable job status in MySQL/SQLite, transactional outbox with a dispatcher, idempotent handlers, retry and cancellation policy, bounded executors for blocking work, and scheduled jobs (arq cron or database schedules with a separate scheduler)."
metadata:
  skill-author: Martanto
---

# FastAPI Background Jobs with arq and a Transactional Outbox

Accept work over HTTP or the CLI, record it durably in the same transaction as its delivery intent, and execute it in retry-safe arq workers.

## Overview

This is an **opt-in module** of the `fastapi-architecture` family. Add it only when the user needs asynchronous, long-running, retried, or scheduled work. It introduces Redis, new tables, and new processes; confirm before adding.

Design (the reference app has the `job_*` and `schedule_*` settings and empty `worker/`, `scheduler/`, `dispatcher/` entry-point packages; the pipeline below is the intended design, not yet implemented there):

```text
API / CLI / Scheduler
  → authorize and validate submission
  → persist job + outbox record in ONE transaction
  → return job reference (HTTP 202 Accepted)
  → dispatcher reads pending outbox rows → enqueues job ID in Redis
  → arq worker loads the persistent job → marks running → runs the application handler
  → persists progress/outputs → marks succeeded / failed / cancelled
```

- **arq requires Redis** as its broker. MySQL/SQLite hold durable job status, schedules, and the outbox. Redis result retention is not job history.
- **Entry points** (`entrypoints/worker/`, `scheduler/`, `dispatcher/`) own only process lifecycle; handlers live in `application/jobs/handlers/` and use the same services and unit of work as the API.
- **Duplicate delivery is expected**; handlers are idempotent and job identities are stable.

`signals` is the example application name.

## When to Use This Skill

Invoke this skill when the user asks to run work in the background, queue jobs, add retries, schedule recurring tasks, add arq workers, dispatch or track job status, or review such code.

Do:

- Add job types, handlers, job status endpoints/CLI commands, and the outbox/dispatcher pipeline.
- Define retry, cancellation, and stale-job recovery policy.
- Add scheduled jobs (fixed maintenance or user-managed).
- Run CPU-bound or blocking work safely off the event loop.

Do not use it for:

- Work that finishes within a request and needs no durability (use plain `async` in the service).
- FastAPI `BackgroundTasks` replacements for trivial fire-and-forget logging.
- Resumable file transfer itself (use `fastapi-tus-uploads`, which then submits ingestion jobs here).
- Core layering or HTTP questions (use `fastapi-architecture`) or exception design (use `fastapi-error-handling`).
- Projects that did not ask for background processing.

## Core Rules

1. **Persist before you enqueue.** Write the job row and an outbox row in one transaction; only the dispatcher talks to Redis for delivery. Never enqueue directly after commit.
2. **Idempotent handlers.** Assume at-least-once delivery. Use a stable job ID, check state before side effects, and write outputs atomically (stage, validate, publish). Queue-level deduplication is not a substitute.
3. **Durable state machine.** `queued → running → succeeded | failed | cancelled`, plus `retrying` with attempt count. A retrying job is nonterminal until success or exhaustion.
4. **Thin arq tasks.** A task loads the container from `ctx` and calls `container.jobs.execute(job_id)`.
5. **Jobs carry no secrets.** Store IDs and parameters, never bearer tokens. Run under an explicit execution identity and apply a documented permission-recheck policy at execution.
6. **Keep transactions short.** Never hold a database transaction across long processing.
7. **Never swallow `asyncio.CancelledError`**, and never turn worker shutdown into a job failure.
8. **Offload blocking/CPU work** to a bounded process or thread executor; cancelling the awaiting coroutine does not stop executor work, so design termination explicitly.
9. **One scheduling mechanism per task**, and never start a scheduler inside FastAPI lifespan.

## Workflow: Adding a Job Type

1. **Domain:** add the job type and states in `domain/jobs/` (entities, `states.py`) with legal transitions.
2. **Application:** add a handler in `application/jobs/handlers/<job_type>.py` that is idempotent and checks cancellation at safe checkpoints; register it with the job service by `job_type`.
3. **Submission:** add a service method that authorizes (`jobs:submit` plus resource checks), validates parameters, and persists job + outbox in one unit of work. Return the job reference.
4. **API / CLI:** add `POST` (202) and status endpoints; add `jobs status` / `jobs list` CLI commands that call the same service.
5. **Infrastructure:** implement the `queue` port (`infrastructure/queues/arq.py`), outbox repository, and job repository with atomic claiming appropriate to MySQL (`FOR UPDATE SKIP LOCKED`) and SQLite (short serialized write transactions).
6. **Worker:** register the task wrapper in `worker/tasks.py`; configure `WorkerSettings` (timeouts, retries, concurrency, result retention) from settings; classify failures in `worker/error_policy.py`.
7. **Settings:** add `job_*` settings (concurrency, timeout, stale-after) and Redis settings.
8. **Tests:** duplicate dispatch, retry without duplicate writes, cancellation, stale recovery, and permanent failure terminal state.

## Output Expectations

- Show the full path of a job: submission transaction, outbox row, dispatcher step, task wrapper, handler, status transitions.
- Specify identity, idempotency key, retry class, timeout, and terminal states for each job type.
- Provide the failure policy table applied to the job's errors.
- Call out engine differences (MySQL vs SQLite claiming) and Redis requirements.
- Flag that the module adds Redis and processes, and ask for confirmation if the user did not explicitly request it.
- Include tests for the failure behaviors listed in `fastapi-error-handling`.

## Best Practices

- Use a unique occurrence identity for scheduled jobs, such as `(schedule_id, scheduled_for)`, enforced by a unique constraint.
- Make the dispatcher a small, stateless loop that retries delivery and marks outbox rows delivered only after Redis accepts them.
- Configure arq explicitly: `job_timeout`, `max_tries`, `max_jobs`, `keep_result`, and queue name.
- Translate explicitly retryable conditions into `arq.Retry(defer=...)` with a bounded delay and attempt cap; record attempt state before retrying.
- If failure-state persistence itself fails, log the original failure and reconcile stale `running` jobs later (`job_stale_after`).
- Report progress through the job row, not Redis results; keep retention bounded (`job_retention_days`).
- Keep UTC for stored times; interpret cron in the schedule's explicit timezone.
- Make each handler report a safe validation `code` on permanent failure so clients can act on it.

## Common Mistakes

- Enqueueing to Redis in the request after `commit()` (a crash between the two loses the job).
- Relying on arq or Redis deduplication instead of idempotent handlers.
- Marking a job succeeded before its outputs are published.
- Retrying every exception, or retrying validation/permission failures forever.
- Treating `OperationalError` as always transient.
- Running CPU-bound libraries directly in the arq event loop.
- Starting the scheduler in the API lifespan (one scheduler per API process).
- Persisting bearer tokens or full request payloads containing secrets in job rows.
- Using Redis as the only record of job status.
- Using two scheduling mechanisms for the same task, or missing a rule for missed runs.
- Holding a transaction open while processing.
- Swallowing `CancelledError`.

## Reference Files

- `references/outbox-and-dispatch.md`: Tables, states, submission transaction, dispatcher loop, atomic claiming per engine, task wrappers.
- `references/worker-and-failure-policy.md`: Worker lifecycle and settings, failure policy, retries, cancellation, executors for blocking work, stale-job recovery.
- `references/scheduling.md`: arq cron vs database schedules, occurrence claiming, missed-run policy, timezone rules, settings-based daily schedules.

## Additional Resources

- arq: https://arq-docs.helpmanual.io/
- Redis: https://redis.io/docs/
- Transactional outbox pattern: https://microservices.io/patterns/data/transactional-outbox.html
- Idempotent consumer pattern: https://microservices.io/patterns/communication-style/idempotent-consumer.html
- MySQL `SKIP LOCKED`: https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html
- SQLite WAL: https://www.sqlite.org/wal.html
