# Configuration and Logging

## Settings (pydantic-settings)

One `Settings(BaseSettings)` class in `config.py` is the only reader of environment variables.

```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=Path(__file__).resolve().parents[2] / ".env",
        env_file_encoding="utf-8",
        extra="forbid",              # unknown keys fail loudly (so TEST_* keys never go in .env)
        hide_input_in_errors=True,   # no secret values in validation errors
    )

    app_name: str = "Signals"
    app_env: Literal["local", "testing", "staging", "production"] = "local"
    app_debug: bool = False
    app_url: HttpUrl = HttpUrl("http://127.0.0.1:8000")
    app_key: SecretStr | None = None
    app_max_body_bytes: int = Field(default=67108864, gt=0)
    db_connection: Literal["mysql", "sqlite"] = "mysql"
    db_password: SecretStr = SecretStr("")
    auth_access_token_minutes: int = Field(default=15, gt=0, le=1440)
    ...
```

Conventions:

- Environment variables override `.env`; `.env` is a template-generated, git-ignored file (`signals env init` copies `.env.example` and generates `APP_KEY` with `secrets.token_urlsafe(48)`, preserving an existing key).
- Constrain every number (`gt`, `ge`, `le`), use `Literal` for enumerations, `SecretStr` for secrets, and `HttpUrl` for URLs.
- Cross-field rules use `@field_validator(..., )` with `ValidationInfo` (for example: Redis host required only when `cache_store == "redis"`; SQLite URL must use `sqlite+aiosqlite:///`).
- Derive values with `@property`, never recompute them at call sites:
  - `database_url` builds `mysql+asyncmy://…` or `sqlite+aiosqlite:///…` via `sqlalchemy.URL.create` (so credentials are encoded).
  - `trusted_hosts` returns `["*"]` for local/testing and the `app_url` host otherwise, unless overridden.
- Tests construct `Settings(_env_file=None, ...)` so a real `.env` never leaks in.
- Names are prefixed by area (`app_`, `db_`, `auth_`, `log_`, and the module prefixes `cache_`, `redis_`, `job_`, `schedule_`).
- Validate secrets at the point of use with a clear failure (`AuthenticationUnavailable` if `APP_KEY` is missing or short), not at import time, so the CLI still runs.
- Modules add their own settings groups only when adopted (`cache_*`, `redis_*`, `job_*`, `schedule_*`).

## Logging (Loguru)

`infrastructure/observability/logging.py::configure_logging(settings)` is called once per process: API lifespan, CLI group callback, worker startup.

- `logger.remove()` then `logger.configure(patcher=_redact)`; `_redact` masks `password|secret|token|api_key|app_key` `name=value` pairs in messages.
- Sinks: colorized stderr, a general file, and an error-only file under `storage/logs/`, UTC timestamps, `enqueue=True` (background writer thread), zip compression, retention days from settings, rotation each UTC day or at `log_max_file_mb`.
- `diagnose=False` always (no local values); `backtrace=settings.app_debug`.
- Level: `settings.log_level` or `DEBUG` when `app_debug` else `INFO`. `log_serialize=True` writes JSON lines.
- `enable_logging=False` installs no sinks (tests).
- Flush with `await logger.complete()` in lifespan shutdown and `ctx.call_on_close(logger.complete)` in the CLI.
- Log each failure once at its owning boundary (API handlers, CLI group, worker). Lower layers only chain causes. See `fastapi-error-handling`.
- Never log credentials, request bodies, upload contents, raw SQL parameters, or settings dumps.
