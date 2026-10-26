---
name: fastapi-tus-uploads
description: "Use when adding or reviewing resumable file uploads for a layered FastAPI backend with a dedicated TUS server (tusd): upload intents bound to owner and destination, authenticated creation/completion hooks, staging storage, upload states, idempotent completion callbacks that create one ingestion job, and reverse-proxy and CORS configuration."
metadata:
  skill-author: Martanto
---

# FastAPI Resumable Uploads with TUS

Let clients upload large files reliably through a dedicated TUS server while FastAPI authorizes, records state, and starts ingestion.

## Overview

This is an **opt-in module** of the `fastapi-architecture` family. Add it only when the user needs resumable or very large uploads. If ingestion runs asynchronously (usual), it also needs `fastapi-jobs-outbox`. Confirm before adding.

Design (the reference app lists this as the intended design; no uploads code exists there yet):

- A **dedicated TUS server** (such as tusd) implements the protocol: creation, offset discovery (`HEAD`), `PATCH` transfer, optional termination/expiration/checksum extensions. FastAPI does **not** implement TUS.
- FastAPI exposes (1) a public API to create an **upload intent** and (2) **internal authenticated hook endpoints** the TUS server calls on creation and completion.
- Both sit behind one reverse proxy: `/api/v1/*` → FastAPI, `/uploads/*` → TUS server.
- Bytes land in **staging storage**. Completion creates an ingestion job that validates and publishes into the live archive.
- `infrastructure/uploads/tus_adapter.py` translates hook payloads into application inputs; `staging.py` manages staged files.

```text
Client ── intent ──► FastAPI (authorize, store intent) ──► {intent_id, tus_endpoint}
Client ── POST/PATCH/HEAD ──► TUS server ──► staging
TUS server ── creation hook ──► FastAPI (authorize)
TUS server ── completion hook ──► FastAPI ──► persist completion + job + outbox
dispatcher ──► Redis ──► arq worker ──► validate staged file, ingest, update status
```

`signals` is the example application name.

## When to Use This Skill

Invoke this skill when the user asks for resumable uploads, TUS, large-file upload with progress/resume, tusd integration, upload hooks, staging, or review of such code.

Do:

- Design the upload intent API, hook endpoints, state machine, and staging layout.
- Configure the proxy and CORS for TUS headers.
- Make completion idempotent and add reconciliation for missed callbacks.
- Bind uploads to the owner and a server-validated destination.

Do not use it for:

- Small uploads that fit a normal multipart request (`python-multipart`).
- Implementing the TUS protocol inside FastAPI.
- Download or streaming endpoints.
- General job processing (use `fastapi-jobs-outbox`) or generic auth/layering (use `fastapi-architecture`).
- Projects that did not ask for resumable uploads.

## Core Rules

1. **Never trust client metadata for paths.** The destination comes from the stored intent (owner + destination ID), validated against approved server locations.
2. **Authorize independently of the public API middleware**: upload creation and every later access (`HEAD`, `PATCH`, termination if enabled), via TUS hooks or an authorization gateway, depending on the TUS server.
3. **Stage, then ingest.** Incomplete uploads stay in staging. Never write chunks into live archive files.
4. **Transfer complete ≠ ingestion succeeded.** Completion moves `uploading → uploaded`; validation and ingestion move through `processing → ready` or `failed`.
5. **Completion hooks are idempotent.** Duplicate callbacks produce one logical ingestion job (unique upload/job identity). Provide reconciliation for missed callbacks.
6. **Persist completion, job, and outbox row in one transaction**, then acknowledge the hook.
7. **Internal hooks are not public resources**: authenticate the TUS server (shared secret or network policy), keep them under `/internal`, and use their own schemas and error format.
8. **Coordinate concurrent ingestion** into the same archive target (for example the same channel and day).

## Workflow: Adding Uploads

1. **Domain:** `domain/uploads/` entities and `states.py` (`pending → uploading → uploaded → processing → ready`; terminal `failed`, `expired`, `cancelled`).
2. **Application:** `application/uploads/service.py` — `create_intent` (authorize `uploads:create` plus destination access), `authorize_creation`, `record_progress`, `complete` (idempotent), `expire`; ports for `upload_storage` and repositories.
3. **API:** `POST /api/v1/uploads` returns `{data: {id, status, tus_endpoint}}`; `GET /api/v1/uploads/{id}` returns status. Internal `POST /internal/tus/hooks` (pre-create, post-finish, post-terminate).
4. **Infrastructure:** upload repository/model, staging implementation, `tus_adapter.py` for payload translation, TUS server config (`deploy/tus/`).
5. **Jobs:** submit an `ingest_upload` job on completion (see `fastapi-jobs-outbox`).
6. **Proxy/CORS:** configure per `references/proxy-and-cors.md`.
7. **Errors:** add `UploadNotFound` (404) and conflict/expired errors; hooks keep protocol error formats.
8. **Tests:** duplicate completion, unauthorized creation, expired upload, interrupted resume, destination tampering.

## Output Expectations

- Show the intent → creation hook → transfer → completion hook → job sequence, with the transaction boundaries.
- Provide state transitions and who triggers each.
- Specify where bytes live at each stage and who may write there.
- Give the exact proxy routes and required headers/CORS exposure.
- State the idempotency key for completion and how missed callbacks are reconciled.
- Flag the added components (TUS server, staging disk, jobs module) and ask for confirmation if not requested.

## Best Practices

- Include the intent ID in TUS metadata and verify it against the stored intent in the creation hook (owner, destination, size limits, allowed types).
- Enforce maximum size and quota in the creation hook, not only at the proxy.
- Expire abandoned uploads with a periodic job and remove their staged bytes.
- Verify checksums (the TUS checksum extension, or after transfer) before ingestion.
- Ingest by validating the staged file, writing to a temporary path next to the target, then atomically publishing.
- Return `Location` URLs that match the public base path (`--base-path` and forwarded headers behind the proxy).
- Keep the hook handler fast: record state, enqueue via the outbox, return; do not process in the hook.
- Log upload ID, owner, and state transitions; never log file contents or bearer tokens.

## Common Mistakes

- Letting client metadata choose the filesystem destination.
- Authorizing only the intent and leaving the TUS endpoints open.
- Writing incoming chunks directly into live archive files.
- Treating the completion hook as proof the file is valid.
- Non-idempotent completion hooks that create duplicate jobs.
- Doing validation/ingestion inside the hook request.
- No reconciliation for missed callbacks or abandoned uploads.
- Stripping TUS headers in the proxy, or missing CORS methods/exposed headers for browser clients.
- Forgetting body-size, timeout, and buffering settings for the upload path.
- Exposing the internal hook route publicly without authentication.

## Reference Files

- `references/tus-lifecycle-and-hooks.md`: Sequence diagram, states, hook contracts, idempotent completion, staging, reconciliation, ingestion.
- `references/proxy-and-cors.md`: Reverse-proxy routing, required headers, sizes/timeouts, browser CORS, and tusd flags.

## Additional Resources

- TUS protocol: https://tus.io/protocols/resumable-upload
- tusd: https://github.com/tus/tusd
- tusd hooks: https://tus.github.io/tusd/advanced-topics/hooks/
- tus-js-client: https://github.com/tus/tus-js-client
- OWASP File Upload Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
