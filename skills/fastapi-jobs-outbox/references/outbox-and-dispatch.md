# Outbox and Dispatch

Layout added by this module:

```text
domain/jobs/                    entities.py, states.py
application/ports/queue.py      QueuePort (enqueue(job_id))
application/jobs/               service.py, dto.py, handlers/<job_type>.py
infrastructure/database/models/ job.py, outbox.py (and schedule.py when schedules are adopted)
infrastructure/database/repositories/ jobs.py (+ outbox access)
infrastructure/queues/arq.py    ArqQueue implementing the port
infrastructure/events/outbox.py outbox reader/marker
entrypoints/worker/             settings.py, lifecycle.py, error_policy.py, tasks.py
entrypoints/dispatcher/main.py
```

## Tables

Job (durable history):

| Column | Notes |
|---|---|
| `id` | Stable public ID (UUID/ULID), also the arq job ID |
| `type` | Registered handler key |
| `status` | `queued`, `running`, `retrying`, `succeeded`, `failed`, `cancelled` |
| `parameters` | JSON; IDs and options only, never tokens |
| `submitted_by` | User/identity ID for the execution identity |
| `attempts`, `max_attempts` | Retry accounting |
| `progress`, `result`, `error_code` | Progress and safe outcome |
| `heartbeat_at` | Updated by the worker; stale-job detection |
| `created_at`, `started_at`, `finished_at` | UTC |
| `idempotency_key` (unique, nullable) | Collapses duplicate submissions / callbacks to one job |

Outbox:

| Column | Notes |
|---|---|
| `id`, `job_id` | One pending row per job |
| `status` | `pending`, `delivered` |
| `attempts`, `last_error`, `available_at` | Delivery retry backoff |
| `delivered_at` | Set after Redis accepts the job |

## Submission transaction

```python
async def submit(self, principal: Principal, job_type: str, parameters: dict) -> JobRecord:
    authorize(principal, "jobs:submit")
    async with self._unit_of_work() as uow:
        job = await uow.jobs.add(type=job_type, parameters=parameters, submitted_by=principal.user_id,
                                 idempotency_key=...)       # unique key returns the existing job
        await uow.outbox.add(job_id=job.id)
        await uow.commit()                                  # job + outbox together
    return job
```

HTTP returns `202 Accepted` with the job reference; the CLI prints the job ID.

## Dispatcher

```python
async def run(container: Container, stop: asyncio.Event) -> None:
    while not stop.is_set():
        delivered = await container.jobs.dispatch_pending(batch=100)   # claim -> enqueue -> mark delivered
        if not delivered:
            await asyncio.wait_for(stop.wait(), timeout=settings.dispatch_poll_seconds)  # idle backoff
```

`dispatch_pending` claims a batch atomically, enqueues each job ID with `queue.enqueue(job_id, _job_id=job_id)`, then marks the row `delivered`. If enqueue fails, increment `attempts`, set `last_error`/`available_at` (bounded backoff), and keep the row pending. Because delivery may repeat (crash after enqueue, before marking), the handler must be idempotent.

## Atomic claiming per engine

| Engine | Strategy |
|---|---|
| MySQL 8+ | `SELECT ... FOR UPDATE SKIP LOCKED LIMIT n` inside one short transaction, then update status/lease |
| SQLite | Short serialized write transaction (`BEGIN IMMEDIATE`), update `pending → claimed` with a lease, limited concurrent writers; enable WAL and a busy timeout |

Use a lease (`claimed_until`) so a crashed dispatcher's rows become claimable again.

## Queue port and arq adapter

```python
# application/ports/queue.py
class JobQueue(Protocol):
    async def enqueue(self, job_id: str) -> None: ...

# infrastructure/queues/arq.py
class ArqJobQueue:
    def __init__(self, pool: ArqRedis) -> None: self._pool = pool
    async def enqueue(self, job_id: str) -> None:
        await self._pool.enqueue_job("run_job", job_id, _job_id=job_id)
```

The Redis pool is created in the container and closed in `aclose()`. Translate Redis connection errors into an application error (503) with `from exc`.

## Task wrapper

```python
# entrypoints/worker/tasks.py
async def run_job(ctx, job_id: str) -> None:
    container = ctx["container"]
    await container.jobs.execute(job_id)
```

`execute(job_id)` loads the job, ignores terminal states (duplicate delivery), marks `running`, resolves the handler by `type`, and records the outcome.
