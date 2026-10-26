---
name: fastapi-error-handling
description: "Use when designing, adding, or reviewing error handling in a layered FastAPI backend: shared domain/application exception base with safe public codes, inheritance-aware HTTP status mapping, three JSON error contracts (HTTP, validation, application), X-Request-ID correlation, opt-in debug diagnostics, streaming failures, single-point logging, and CLI/worker failure policy."
metadata:
  skill-author: Martanto
---

# FastAPI Error Handling

Define transport-independent exceptions, map them to HTTP once, and keep every failure safe, correlated, and logged exactly once.

## Overview

Errors are modeled in the domain and application layers without any HTTP knowledge. Only `entrypoints/api/errors/` turns them into responses, so the same exceptions serve the API, CLI, and workers.

- A shared base class (`<App>Error` in `domain/errors.py`) carries a stable `code` and a safe `public_message`. `DomainError` and `ApplicationError` extend it.
- The API maps exception classes to statuses by walking the class hierarchy (closest mapped ancestor wins; default 500).
- Three response contracts exist, chosen by exception type, never by the `Accept` header: HTTP errors, validation errors (422), and application/unexpected errors.
- Every response carries a server-generated `X-Request-ID`, produced by pure-ASGI middleware outside Starlette's server-error boundary.
- Diagnostics (`debug`) appear only when `Settings.app_debug=True` and never contain locals, source, headers, or request data.

This skill is part of the `fastapi-architecture` family; the layering rules live there. `signals` is the example application name.

## When to Use This Skill

Invoke this skill when the user asks to add, change, or review exception classes, status mapping, error responses, validation error formatting, request IDs, error logging, or failure behavior in a FastAPI backend.

Do:

- Add a new domain or application error and map it to a status.
- Build or fix exception handlers, response schemas, and OpenAPI error documentation.
- Review a codebase for leaked internals (SQL, paths, tokens), double logging, wrong statuses, or swallowed exceptions.
- Define CLI exit behavior and (when jobs exist) worker failure classification.

Do not use it for:

- Layering, routing, or persistence questions in general (use `fastapi-architecture`).
- Frontend error display (use `react-fastapi-frontend`).
- Protocol-level errors of a TUS server (use `fastapi-tus-uploads`).
- Non-FastAPI services.

## Core Rules

1. Exceptions never carry HTTP status codes or response objects.
2. `public_message` is safe by construction: no SQL, tokens, paths, hostnames, driver messages, or submitted values. Diagnostic text goes in the exception message, which is logged and shown only in debug.
3. Catch narrowly where a library failure is recognized; preserve the cause (`raise X from exc`). Never convert a broad `Exception`, `OperationalError`, or `IntegrityError` into a retryable or client error without inspecting the specific condition.
4. Absence is a decision for the service (`None` → `VolcanoNotFound`), not for the repository.
5. Register handlers for the shared base, `RequestValidationError`, Starlette `HTTPException`, and `Exception`. Register them before including routers.
6. Report each failure once, at the owning boundary, with the request ID.
7. Never wrap or append to a started streaming response.

## Workflow: Adding an Error

1. Pick the layer: a business-rule violation → `domain/errors.py` (subclass `DomainError`); a use-case or dependency failure → `application/errors.py` (subclass `ApplicationError` or a closer ancestor).
2. Define `code` (stable, snake_case, public) and `public_message` (safe, user-facing). Reuse an existing `code` when clients should treat both the same (for example `service_unavailable`).
3. Map the class in `api/errors/mappings.py::STATUSES`. A subclass inherits its ancestor's status, so add an entry only when the status differs.
4. Raise it from the service with an optional diagnostic message (`raise VolcanoNotFound(f"No volcano with code {code}.")`).
5. For library failures, translate in the infrastructure adapter with `from exc`.
6. Add a test asserting status, `error.code`, `meta.request_id` equals the `X-Request-ID` header, and that no internals appear in the body.

## Output Expectations

- Show the exception class, its `code`/`public_message`, the status mapping, and the raising site.
- Show response bodies for the affected contract(s) (see `references/api-error-contracts.md`), including `X-Request-ID` and any protocol headers.
- State the logging level and where the failure is reported.
- For reviews, list leaks and policy violations with file, rule, and fix, ordered by severity.
- Include tests for the failure path, not just success.

## Best Practices

- Keep one public `code` per client-actionable meaning; group infrastructure outages under `service_unavailable` (503).
- Use the same error for different authentication failures (unknown email, wrong password, inactive account) so responses never reveal which accounts exist.
- Add `WWW-Authenticate: Bearer` to every `AuthenticationRequired` response; preserve `Allow` and `Retry-After`.
- Validation messages come from an allowlist keyed by Pydantic error `type`, with a generic fallback; field paths drop the `body` prefix and keep `query`, `path`, `header`, `cookie`.
- Keep FastAPI `debug=False`; implement diagnostics in the handlers so the JSON contract cannot be bypassed.
- Let the unit of work roll back on exceptions; do not catch just to roll back.
- At the CLI boundary convert known failures to `ClickException` with safe text and a nonzero exit; log unexpected ones with a traceback and re-raise.
- Test failure paths explicitly: 404 stays 404, 403 writes nothing, rollback on commit failure, safe 500 with correlation ID.

## Common Mistakes

- **HTTP status in an exception** or `HTTPException` raised from services.
- **Catching `Exception`** in a repository and turning "not found" into a 500/503.
- **Treating every `OperationalError` as transient** or every `IntegrityError` as a conflict.
- **Leaking internals** in `public_message`, validation errors (submitted values), or 5xx bodies.
- **Logging the same traceback in several layers** instead of once at the boundary.
- **Swallowing `asyncio.CancelledError`** or turning worker shutdown into a job failure.
- **Letting FastAPI `debug=True`** render HTML tracebacks outside the contract.
- **Request ID generated inside route middleware** so server-level errors lack it.
- **Returning a JSON error after streaming began.**
- **Mapping by exact class only**, so new subclasses fall through to 500.
- **Forgetting to register handlers before including routers**, so OpenAPI lacks the error models.
- **Domain errors importing application code**, inverting the dependency direction.

## Reference Files

- `references/error-model.md`: Base class, domain and application hierarchies, narrow translation of library failures, status mapping table, CLI and worker failure policy.
- `references/api-error-contracts.md`: The three JSON contracts and schemas, handlers and registration, request ID middleware, debug mode, streaming failures, logging, and the failure verification list.

## Additional Resources

- Exception Handling Best Practices in Python: A FastAPI Perspective (Hyunil Kim): https://medium.com/delivus/exception-handling-best-practices-in-python-a-fastapi-perspective-98ede2256870
- FastAPI error handling: https://fastapi.tiangolo.com/tutorial/handling-errors/
- Starlette exceptions and middleware: https://www.starlette.io/exceptions/
- RFC 9110 status codes: https://www.rfc-editor.org/rfc/rfc9110#name-status-codes
- OWASP Error Handling Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html
