---
name: fastapi-architecture
description: "Use when designing, scaffolding, extending, reviewing, or refactoring a FastAPI backend with a layered domain/application/infrastructure/entrypoints structure: composition root, unit of work, async SQLAlchemy + Alembic, pydantic-settings, bearer auth with roles and permissions, versioned routers, response envelopes, Click CLI, seeders, Loguru logging, and tests. Background jobs, uploads, and caching are separate opt-in skills."
metadata:
  skill-author: Martanto
---

# FastAPI Layered Architecture

Design and review FastAPI backends in which business rules, use cases, infrastructure, and transports (HTTP, CLI, and optionally workers) are separated and share one set of application services.

## Overview

This skill is the core of a family of FastAPI skills derived from a working reference backend (the "Signals" seismic platform; `signals` is only an example application name). Replace it with the project's package name.

Always applied:

- **Four layers** under `src/<app>/`: `domain/`, `application/`, `infrastructure/`, `entrypoints/`. Apply the full structure to every FastAPI backend, including small ones.
- **One composition root**, `bootstrap.py`, builds a frozen `Container`. Entry points own its lifecycle and call `await container.aclose()`.
- **Application services** receive a `UnitOfWorkFactory`, open `async with self._unit_of_work() as uow`, and depend only on domain types and `Protocol` ports.
- **Secure-by-default routing**: a protected `router` (bearer token required) and an explicit `public_router`.
- **Stable contracts**: `/api/v1` versioning, `{data}` envelopes, one error contract family (see `fastapi-error-handling`), `X-Request-ID` on every response.
- **Configuration** through pydantic-settings; **Click CLI** that reuses the same services; **Alembic** migrations run as an explicit step; **Loguru** logging.

When working in an existing project, inspect its layout, dependency versions, settings, session handling, error handlers, and tests first. Preserve working conventions unless a rule here (security, correctness, layer boundary) requires a change. Recommend incremental changes, not rewrites, unless asked.

## When to Use This Skill

Invoke this skill when the user asks to design, scaffold, extend, review, or refactor a FastAPI backend that follows (or should follow) a layered domain/application/infrastructure/entrypoints architecture.

Do:

- Scaffold a new backend or add a feature slice (entity, port, service, model, repository, migration, schema, router, CLI command, tests).
- Decide which layer, folder, and file code belongs in.
- Add or review authentication, roles/permissions, response envelopes, pagination, middleware, settings, logging, the CLI, seeders, or migrations.
- Review a FastAPI codebase against the architecture checklist.

Do not use it for:

- Frontend work (use `react-fastapi-frontend`) or chart rendering (use `large-timeseries-echarts`).
- Single-file scripts or non-API utilities. For any FastAPI backend, apply the full four-layer structure, even for small APIs; do not propose a collapsed variant.
- Non-FastAPI frameworks or non-Python backends.
- Seismology data processing itself (use `obspy`).
- Replacing an established architecture without an explicit migration request.

## Capability Modules (Opt-In)

The layered core above is always applied. The modules below add infrastructure, dependencies, and operational burden, so add one only when the user asks for it or the requirement clearly needs it. When a request implies one (for example "process uploads in the background"), name the module, say what it adds, and confirm before scaffolding it. Do not create empty `worker/`, `scheduler/`, `dispatcher/`, or `uploads/` packages in advance.

| Need | Module (skill) | Adds |
|---|---|---|
| Long-running or asynchronous work, retries, schedules | `fastapi-jobs-outbox` | Redis, arq, job/outbox tables, dispatcher, worker (and scheduler) entry points |
| Large or resumable file uploads | `fastapi-tus-uploads` | A TUS server (tusd), upload tables, internal hooks, staging storage. Requires `fastapi-jobs-outbox` if ingestion is asynchronous |
| Read-through response caching | `fastapi-cashews-caching` | cashews (disk or Redis store), cache decorator, tag-clearing CLI command |
| Detailed failure contracts beyond the baseline | `fastapi-error-handling` | Always relevant to the API; load it when adding or reviewing error handling |

Redis is required only by the jobs module and by the Redis cache store. A project with neither needs no Redis.

## Core Rules

1. **Dependency direction:** `entrypoints → application → domain`; `infrastructure → application + domain`. Domain imports nothing from the other layers. Application imports domain and its own ports, never FastAPI, Click, arq, SQLAlchemy, or HTTP schemas.
2. **Ports are `typing.Protocol` classes** in `application/ports/`; infrastructure implements them; `bootstrap.py` is the only place that connects them.
3. **Domain entity ≠ database model.** Entities are frozen dataclasses (`@dataclass(frozen=True, slots=True)`); ORM models live in `infrastructure/database/models/`; repositories convert between them and return domain or application types.
4. **Thin transports:** routers, CLI commands, and tasks parse input, call one application service, and format output. No business logic or queries.
5. **Authorization at three levels:** middleware or a dependency resolves identity; `require_permission(...)` dependencies enforce endpoint permissions; services enforce ownership and business policy after loading the resource.
6. **Secure by default:** register new routes on the protected `router`. Use `public_router` only for login, refresh, or liveness, with a comment saying why.
7. **One unit of work per operation.** Never share a mutable session across requests or jobs. Reads and writes go through `async with self._unit_of_work() as uow`; call `await uow.commit()` explicitly; uncommitted work rolls back on exit.
8. **Errors carry no HTTP knowledge.** See `fastapi-error-handling`.
9. **Migrations are an explicit step** (`signals database migrate`), never run from API or worker startup. Schema belongs to Alembic; reference data belongs to seeders.
10. **Settings are validated and immutable in use.** Read configuration only through `Settings`; secrets are `SecretStr`; use `extra="forbid"` so typos fail loudly.

## Workflow: Adding a Feature Slice

1. **Domain:** add the entity under `domain/<feature>/` (and states/policies if it has rules). Add domain errors to `domain/errors.py` only for business-rule failures.
2. **Application:** add `application/<feature>/dto.py` (frozen dataclasses), extend `application/ports/repositories.py` and `unit_of_work.py`, write `application/<feature>/service.py` taking a `UnitOfWorkFactory`.
3. **Infrastructure:** add the SQLAlchemy model (`Base`, `TimestampMixin`), the repository (maps model ↔ domain, filters `deleted_at IS NULL`, translates recognized library errors with `raise ... from exc`), wire it into `SqlAlchemyUnitOfWork`, and write an Alembic migration reviewed for MySQL and SQLite.
4. **Bootstrap:** construct the service in `build_container` and add it to `Container`.
5. **API:** add Pydantic schemas in `api/v1/schemas/` (named envelope subclasses of `ResourceResponse[...]`), a dependency in `api/dependencies/services.py`, and a router in `api/v1/routers/`; map application results to schemas with small mapper functions. Register the router in `api/v1/router.py`.
6. **Errors:** add new application errors to `application/errors.py` and their statuses to `api/errors/mappings.py`.
7. **CLI (if useful):** add a Click command that calls the same service; build the container once and close it.
8. **Tests:** unit (services with fakes, settings, mappings), integration (API with `httpx`, migrations), and the failure behaviors listed in `fastapi-error-handling`.
9. **Docs:** write Google-style docstrings with doctest `Example:` blocks (see `google-python-docstrings`).

## Output Expectations

When asked for design or code, produce:

- **Placement first.** State the layer and file for each piece using the layout in `references/structure-and-layers.md`; for new code, show the file tree of what is added or changed.
- **Code that follows the rules.** Python 3.11+, full type hints, Pydantic v2, SQLAlchemy 2.0 async style (`Mapped`, `mapped_column`, `select`), `Protocol` ports, `uv` commands (`uv add`, `uv sync`, `uv run`), never `pip`.
- **Complete vertical slices** (entity → port → service → model/repository → migration → schema → router → bootstrap → tests) unless the user asked for one piece.
- **Contract-faithful responses:** envelopes, `401` vs `403`, `202 Accepted` for job submission, `X-Request-ID`.
- **Explicit module decisions.** If a request touches an opt-in module, say so and ask to confirm before adding it.
- **Trade-offs with a recommendation**, not a survey, for decisions the user must make.
- **For reviews:** findings ordered by severity (correctness and security first), each with file, violated rule, and a concrete fix; note what already conforms; no unrelated rewrites.
- **A verification note:** which commands cover the change (`uv run pytest`, `uv run ruff check`, `uv run signals database migrate`) and anything not run.

## Best Practices

- Keep entities frozen; add behavior only when a business rule needs it. Reference data may start as plain data.
- Build the `Container` without connecting (`build_container` must not touch the database); connect lazily through the engine.
- Use `pool_pre_ping=True`, `expire_on_commit=False`, async drivers (`asyncmy`, `aiosqlite`), and enable SQLite foreign keys on connect. Add WAL and a busy timeout for SQLite deployments with concurrent writers.
- Soft-delete with `deleted_at`; every repository read filters it. Use a shared `Base` with a constraint naming convention and a `BigId` type that autoincrements on SQLite.
- Return application DTOs from services, and map DTOs to HTTP schemas in the router layer. Use `response_model_exclude_unset=True` when optional sections are included on request.
- Keep API versions as separate routers and schemas sharing services and one migration history.
- Protect against abuse at the edge of the stack: trusted-host and request-body-limit middleware outside the app, gzip inside, docs and OpenAPI only in `local`.
- Make destructive CLI commands refuse unless `APP_ENV != production` and `APP_DEBUG=True`, and ask for confirmation.
- Keep Click commands thin: load settings, configure logging, call `asyncio.run()` on one async function that builds and closes the container.
- Redact secrets in log messages, disable `diagnose`, enable `backtrace` only in debug, and flush with `await logger.complete()` at shutdown.
- Test with `Settings(_env_file=None, ...)` so a developer's `.env` never affects tests; load test-only variables from a separate `.env.testing`.

## Common Mistakes

- **Layer leakage:** importing `fastapi`, `Request`, `sqlalchemy`, or arq context into `application/` or `domain/`; returning ORM objects or HTTP schemas from services.
- **Fat routers:** business rules, queries, or ownership checks inside route functions.
- **Public by accident:** adding a route to `public_router`, or bypassing `get_principal`, so it needs no token.
- **Sharing a session** across tasks or holding a transaction around long processing; forgetting `await uow.commit()` (changes silently roll back).
- **Per-process work in the wrong place:** running migrations, seeders, or schedulers from API startup.
- **Skipping the soft-delete filter** in one repository query so deleted rows leak into responses.
- **Autogenerated migrations applied unreviewed**, or SQLite-incompatible alterations without batch mode; different model sets per database engine.
- **Reading `os.environ` directly** instead of `Settings`; adding unvalidated settings; letting unknown env keys pass.
- **Calling `Settings()` in tests** and picking up the developer's real `.env`.
- **Putting reference-data seeding behind the API** or letting seeders commit (the entry point owns the transaction).
- **Adding opt-in modules unasked**: Redis, arq, TUS, or cache scaffolding in a project that did not request them.
- **Mixing concerns in `bootstrap.py`**: business logic or request-scoped state in the composition root.
- **Logging secrets or request bodies**, or configuring logging more than once per process.

## Reference Files

Read only what the task needs.

- `references/structure-and-layers.md`: Directory layout, layer responsibilities, domain entity vs database model, ports, unit of work, composition root and container lifecycle.
- `references/api-conventions.md`: Application builder, middleware stack, routers and secure-by-default routing, authentication and permissions, envelopes and pagination, request lifecycle.
- `references/configuration-and-logging.md`: pydantic-settings patterns, derived properties, environment precedence, Loguru setup, redaction, rotation.
- `references/database-cli-and-testing.md`: SQLAlchemy engine/base/models, repositories, Alembic, seeders, Click CLI, destructive-command guards, test layout, review checklist.

Related skills: `fastapi-error-handling`, `fastapi-jobs-outbox`, `fastapi-tus-uploads`, `fastapi-cashews-caching`.

## Additional Resources

- FastAPI: https://fastapi.tiangolo.com/
- Pydantic v2: https://docs.pydantic.dev/latest/
- pydantic-settings: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
- SQLAlchemy 2.0 asyncio: https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
- Alembic batch migrations (SQLite): https://alembic.sqlalchemy.org/en/latest/batch.html
- Click: https://click.palletsprojects.com/
- Loguru: https://loguru.readthedocs.io/
- uv: https://docs.astral.sh/uv/
- Cosmic Python (ports, adapters, unit of work): https://www.cosmicpython.com/
