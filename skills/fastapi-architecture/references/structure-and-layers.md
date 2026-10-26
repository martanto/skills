# Structure and Layers

`signals` is the example application package; replace it. Paths marked *(module)* belong to an opt-in skill and are created only when that module is added.

## Stack (core)

| Component | Technology |
|---|---|
| API | FastAPI |
| Validation, response schemas | Pydantic v2 |
| Configuration | pydantic-settings |
| Database | MySQL (`asyncmy`) or SQLite (`aiosqlite`) |
| Database access | SQLAlchemy 2.0 async |
| Migrations | Alembic (async template) |
| Auth | Bearer JWT access tokens (`pyjwt`), hashed refresh tokens, Argon2 (`pwdlib[argon2]`) |
| Logging | Loguru |
| CLI | Click |
| Package manager | `uv` |

Opt-in: arq + Redis (`fastapi-jobs-outbox`), tusd (`fastapi-tus-uploads`), cashews (`fastapi-cashews-caching`).

## Directory Layout

```text
backend/
├── pyproject.toml            # [project.scripts] signals = "signals.entrypoints.cli.main:cli"
├── alembic.ini
├── migrations/               # env.py, migration_helpers.py, script.py.mako, versions/
├── tests/                    # unit/, integration/, e2e/, conftest.py
└── src/signals/
    ├── config.py             # Settings (pydantic-settings)
    ├── bootstrap.py          # Container + build_container(settings)
    ├── shared/               # tiny pure helpers with no layer dependencies (time.py, geo.py)
    ├── domain/
    │   ├── errors.py         # <App>Error base + DomainError subclasses
    │   ├── auth/             # principal.py (Principal.can), access.py (built-in role codes)
    │   └── <feature>/        # frozen dataclass entities, states, policies
    ├── application/
    │   ├── errors.py         # ApplicationError family
    │   ├── ports/            # repositories.py, unit_of_work.py, security.py (Protocols)
    │   ├── auth/             # authentication.py, authorization.py (authorize()), dto.py
    │   └── <feature>/        # service.py, dto.py
    ├── infrastructure/
    │   ├── config/           # env_file helpers
    │   ├── database/
    │   │   ├── base.py       # Base, BigId, TimestampMixin
    │   │   ├── engine.py     # create_engine, create_session_factory
    │   │   ├── unit_of_work.py
    │   │   ├── management.py # create/drop/exists database
    │   │   ├── models/       # ORM models
    │   │   ├── repositories/ # SqlAlchemy<Feature>Repository
    │   │   ├── seeders/      # Seeder ABC, DatabaseSeeder, registry
    │   │   └── seeds/data/   # JSON/CSV reference data
    │   ├── security/         # passwords.py, tokens.py, keys.py
    │   ├── observability/    # logging.py
    │   ├── health.py
    │   └── cache/            # (module) fastapi-cashews-caching
    └── entrypoints/
        ├── api/
        │   ├── app.py        # Application(FastAPI) builder; app = Application.configure()...create()
        │   ├── lifespan.py
        │   ├── cache.py      # (module) route cache decorator
        │   ├── errors/       # see fastapi-error-handling
        │   ├── dependencies/ # services.py, authentication.py, authorization.py
        │   ├── middleware/   # request_id.py, trusted_host.py, body_limit.py
        │   ├── internal/     # (module) tus hooks
        │   └── v1/           # router.py, routers/, schemas/ (and resources/ when mappers are shared)
        ├── cli/              # main.py, settings.py, output.py, commands/
        ├── worker/           # (module) arq
        ├── scheduler/        # (module)
        └── dispatcher/       # (module)
```

Group by feature inside each layer (`volcanoes/`, `auth/`), not by technical type across layers.

## Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Domain | Business rules, entities, state transitions, error base class |
| Application | Use cases, authorization, orchestration, transaction boundaries, ports |
| Infrastructure | SQLAlchemy, security primitives, logging, storage, external integrations |
| Entry points | HTTP, CLI, worker execution, scheduling, dispatch |

Application services never depend on FastAPI requests, Click contexts, arq contexts, or HTTP schemas.

## Domain Entities vs Database Models

| Aspect | Domain entity | Database model |
|---|---|---|
| Purpose | Business information | Table mapping |
| Implementation | `@dataclass(frozen=True, slots=True)` | SQLAlchemy ORM class |
| Dependencies | None on SQLAlchemy | SQLAlchemy, sessions |
| Mutability | Frozen | Mutable, session-tracked |
| Validation | Annotations don't validate; frozen blocks reassignment only | Column types, lengths, uniqueness, indexes |

```python
# domain/volcanoes/volcano.py
@dataclass(frozen=True, slots=True)
class Volcano:
    name: str
    code: str
    ...

# infrastructure/database/repositories/volcanoes.py
def _to_summary(row) -> VolcanoSummary:
    model = row[0]
    return VolcanoSummary(
        id=model.id,
        volcano=VolcanoData(**{f.name: getattr(model, f.name) for f in fields(VolcanoData)}),
        nearest_counts={...},
    )
```

Repositories convert model ↔ entity. Similar fields are intentional; add domain behavior only when a rule needs it.

Application read models (`VolcanoSummary`, `VolcanoDetail`) are frozen dataclasses in `application/<feature>/dto.py`; they wrap entities with query-specific data such as counts.

## Ports and the Unit of Work

Repository and unit-of-work interfaces are `typing.Protocol` classes, so infrastructure needs no inheritance:

```python
# application/ports/unit_of_work.py
class UnitOfWork(Protocol):
    @property
    def users(self) -> UserRepository: ...
    @property
    def volcanoes(self) -> VolcanoRepository: ...
    async def __aenter__(self) -> Self: ...
    async def __aexit__(self, exc_type, exc, traceback) -> None: ...
    async def commit(self) -> None: ...

UnitOfWorkFactory = Callable[[], UnitOfWork]
```

```python
# infrastructure/database/unit_of_work.py
class SqlAlchemyUnitOfWork:
    def __init__(self, session_factory): self._session_factory = session_factory; self._session = None

    async def __aenter__(self):
        self._session = self._session_factory()
        self.users = SqlAlchemyUserRepository(self._session)
        self.volcanoes = SqlAlchemyVolcanoRepository(self._session)
        return self

    async def __aexit__(self, exc_type, exc, tb):
        if self._session is not None:
            try:
                await self._session.rollback()
            finally:
                await self._session.close()
                self._session = None

    async def commit(self):
        if self._session is None:
            raise RuntimeError("Unit of work is not open")
        await self._session.commit()
```

Services:

```python
class VolcanoService:
    def __init__(self, unit_of_work: UnitOfWorkFactory) -> None:
        self._unit_of_work = unit_of_work

    async def show(self, code, relations):
        async with self._unit_of_work() as uow:
            summary = await uow.volcanoes.get_summary(code)
            if summary is None:
                raise VolcanoNotFound(f"No volcano with code {code}.")
            ...
```

Rules: rollback always runs on exit (a no-op after commit); writes need an explicit `commit()`; the service decides whether absence is "not found", the repository just returns `None`.

## Composition Root

```python
@dataclass(frozen=True, slots=True)
class Container:
    settings: Settings
    engine: AsyncEngine
    authentication: AuthenticationService
    users: UserService
    volcanoes: VolcanoService
    # optional modules add: cache, jobs, ...

    async def aclose(self) -> None:
        await self.engine.dispose()          # module resources close here too


def build_container(settings: Settings) -> Container:
    engine = create_engine(settings)          # does not connect
    session_factory = create_session_factory(engine)

    def unit_of_work() -> SqlAlchemyUnitOfWork:
        return SqlAlchemyUnitOfWork(session_factory)

    passwords = Argon2PasswordHasher()
    tokens = JwtTokenService(...)
    return Container(settings=settings, engine=engine, ..., volcanoes=VolcanoService(unit_of_work))
```

| Entry point | Container lifecycle |
|---|---|
| FastAPI | `lifespan`: build at startup, `aclose()` in `finally` |
| Click | Build inside the async function passed to `asyncio.run()`; `aclose()` in `finally` |
| Worker / scheduler / dispatcher *(modules)* | Startup/shutdown hooks or process lifecycle |

## API Versioning

`entrypoints/api/v1/router.py` carries the `/api/v1` prefix. A future version adds `v2/` with its own routers and schemas; versions share services and one migration history.
