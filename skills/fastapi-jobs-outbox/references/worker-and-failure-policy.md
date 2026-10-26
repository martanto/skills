# Worker Lifecycle and Failure Policy

## Worker settings

```python
# entrypoints/worker/settings.py
class WorkerSettings:
    functions = [run_job]
    redis_settings = RedisSettings(host=..., port=..., database=..., password=...)
    on_startup = startup            # lifecycle.py: configure_logging, build_container, ctx["container"]
    on_shutdown = shutdown          # await container.aclose(); await logger.complete()
    max_jobs = settings.job_concurrency
    job_timeout = settings.job_timeout
    max_tries = ...                 # explicit
    keep_result = ...               # short; durable history is in the database
```

Settings used: `job_backend` (`redis`), `job_concurrency`, `job_max_workers` (`auto` or int), `job_timeout`, `job_stale_after`, `job_retention_days`. Worker startup builds its own container; shutdown releases it.

## Execution flow

1. Load the persistent job and its execution policy; if terminal, return (duplicate delivery).
2. Mark `running`, set `started_at`, `heartbeat_at`, increment `attempts` (one short transaction).
3. Run the handler outside any transaction; update `progress` and `heartbeat_at` periodically.
4. Persist outputs atomically (stage → validate → publish), then mark `succeeded` with `finished_at`.
5. On failure, classify and apply the policy below.

## Failure policy

| Failure | Action |
|---|---|
| Invalid content | Mark `failed` with a safe validation code; no automatic retry |
| Permanent authorization or resource-state failure | Mark `failed`; no retry |
| Recognized temporary storage/database failure | `raise arq.Retry(defer=backoff(attempt))` within the attempt cap; keep status nonterminal (`retrying`) |
| Unexpected programming failure | Mark `failed`, log traceback, surface for investigation |
| Cooperative cancellation | Record `cancelled` at a safe checkpoint and propagate cancellation |

`worker/error_policy.py` classifies exceptions: application errors expose `code`; adapters translate recognized library failures (`PersistenceUnavailable`, `StorageUnavailable`) that are retryable. An exception does not by itself define a retry policy.

```python
def classify(exc: BaseException) -> Outcome:
    if isinstance(exc, asyncio.CancelledError):
        raise exc                                   # never swallow
    if isinstance(exc, (PersistenceUnavailable, StorageUnavailable)):
        return Outcome.retry
    if isinstance(exc, (InvalidContent, PermissionDenied, InvalidArchiveState)):
        return Outcome.fail_permanent
    return Outcome.fail_unexpected
```

- On `Retry`, record attempt state first; exhaustion becomes a durable `failed` with a safe code.
- If persisting the failure state fails, log the original failure and let stale-job recovery reconcile it.
- Use `try/finally` and context managers for cleanup (temporary files, locks, executors).

## Cancellation

Cancellation is cooperative: the handler checks the job's `cancel_requested` flag (or an event) at safe checkpoints, cleans up, records `cancelled`, and propagates `CancelledError`. The API/CLI sets the flag through the job service after authorizing.

## Blocking and CPU-bound work

Seismic and similar libraries may block or use significant CPU.

- Use a bounded `ProcessPoolExecutor` (or a separate processing process) for CPU-bound work; threads for blocking I/O or GIL-releasing libraries.
- Size pools from settings (`job_max_workers`), never unbounded.
- Cancelling the awaiting coroutine does not stop executor work; design termination (worker-side flag checks, process kill on timeout).
- Pass small, picklable arguments (paths, IDs), not sessions or containers.
- Keep database transactions out of long processing steps.

## Stale-job recovery

A periodic maintenance job (arq cron) finds `running` jobs whose `heartbeat_at` is older than `job_stale_after` and re-queues them (through the outbox) or marks them failed according to policy. Handlers must tolerate being re-run.

## Verification

- Retryable jobs recover without duplicating writes.
- Permanent failures and exhausted retries leave durable terminal states.
- Duplicate delivery of a finished job is a no-op.
- Cancellation records `cancelled` and does not mark failure.
- Worker shutdown mid-job leaves the job recoverable.
