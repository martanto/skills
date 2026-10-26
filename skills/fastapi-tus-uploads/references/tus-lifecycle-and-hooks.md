# TUS Lifecycle and Hooks

## Sequence

```mermaid
sequenceDiagram
    participant C as TUS Client
    participant A as FastAPI
    participant T as TUS Server
    participant DB as Database
    participant D as Dispatcher
    participant R as Redis
    participant W as arq Worker
    participant S as Storage

    C->>A: Create upload intent
    A->>A: Authenticate and authorize archive access
    A->>DB: Store upload intent
    A-->>C: Intent ID and TUS endpoint
    C->>T: POST upload creation
    T->>A: Authorize creation through hook/gateway
    A-->>T: Authorization result
    T-->>C: 201 Created and Location
    C->>T: PATCH bytes at Upload-Offset
    T->>S: Persist staged bytes
    T-->>C: 204 and updated Upload-Offset
    Note over C,T: After interruption
    C->>T: HEAD upload URL
    T-->>C: Current Upload-Offset
    C->>T: PATCH remaining bytes
    T->>S: Persist remaining bytes
    T->>A: Authenticated completion hook
    A->>DB: Persist completion, job, and outbox record
    A-->>T: Hook acknowledgement
    D->>DB: Read pending outbox record
    D->>R: Enqueue job ID
    R->>W: Deliver ingestion job
    W->>S: Validate staged file and ingest
    W->>DB: Update job and upload status
```

## States

```text
pending → uploading → uploaded → processing → ready
```

Terminal alternatives: `failed`, `expired`, `cancelled`. Transitions are enforced in `domain/uploads/states.py`; the service rejects illegal ones with a conflict error.

| Transition | Trigger |
|---|---|
| `pending → uploading` | Creation hook authorizes and the TUS server creates the upload |
| `uploading → uploaded` | Completion hook (all bytes staged) |
| `uploaded → processing` | Ingestion job starts |
| `processing → ready` | Ingestion published |
| `* → failed` | Permanent validation/ingestion failure |
| `pending/uploading → expired` | Expiry job |
| `* → cancelled` | Owner terminates (if enabled) |

## Upload intent API

`POST /api/v1/uploads` (permission `uploads:create`):

```json
{"data": {"id": "upload-123", "status": "pending", "tus_endpoint": "https://example.com/uploads/"}}
```

The service verifies the caller may write to the destination archive (not read-only, enabled, owned), stores `(upload_id, owner_id, destination_id, declared_size, filename)`, and returns the intent. The client then sends the intent ID in TUS metadata.

## Hook endpoints (internal)

Mounted under `entrypoints/api/internal/` and excluded from the public OpenAPI.

| Hook | Action |
|---|---|
| pre-create | Look up the intent from metadata; check owner, destination, size, state `pending`; reject otherwise |
| post-create | Record the TUS upload ID, state `uploading` |
| post-receive (optional) | Update offset/progress cheaply |
| post-finish | Idempotent completion (below) |
| post-terminate | Mark `cancelled`, schedule staged-byte cleanup |

Authenticate hooks (shared secret header or private network) and validate the payload with schemas in `api/internal/schemas/tus.py`. Respond in the format the TUS server expects. Failures must not leak internals.

## Idempotent completion

```python
async def complete(self, tus_upload_id: str) -> UploadRecord:
    async with self._unit_of_work() as uow:
        upload = await uow.uploads.get_by_tus_id_for_update(tus_upload_id)
        if upload is None:
            raise UploadNotFound()
        if upload.status in {UPLOADED, PROCESSING, READY}:       # duplicate callback
            return upload
        upload = upload.transition(UPLOADED)                      # domain rule
        await uow.uploads.save(upload)
        job = await uow.jobs.add(type="ingest_upload", parameters={"upload_id": upload.id},
                                 idempotency_key=f"ingest_upload:{upload.id}")
        await uow.outbox.add(job_id=job.id)
        await uow.commit()
    return upload
```

The unique `idempotency_key` guarantees one logical ingestion job even under concurrent duplicate callbacks.

## Staging

- Layout: `storage/staging/<upload_id>/` (or a dedicated disk) with the TUS server's data and `.info` files.
- The TUS server writes only to staging; the worker reads from staging and writes to the archive.
- Workers and the TUS server must see the same staging path.
- Remove staged bytes after successful ingestion, termination, or expiry.

## Ingestion handler

1. Mark upload `processing`.
2. Validate the staged file (format, size, checksum).
3. Write to a temporary file beside the destination; fsync.
4. Atomically publish (rename) into the archive; coordinate with other ingestions targeting the same channel/day.
5. Mark `ready`, delete staging, clear related caches (`fastapi-cashews-caching`) if applicable.
6. On permanent failure mark `failed` with a safe code; retry only recognized temporary storage/database failures.

## Reconciliation

A periodic job lists staged uploads whose TUS `.info` shows complete but whose database state is still `uploading`, and completes them idempotently. A second job expires abandoned uploads past their TTL.
