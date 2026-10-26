# Error Model

## Shared Base

The base lives in the domain layer so domain and application errors share one contract without the domain importing the application.

```python
# domain/errors.py
class SignalsError(Exception):                      # name it <App>Error
    code: ClassVar[str] = "internal_error"
    public_message: ClassVar[str] = "An unexpected error occurred."

    def __init__(self, message: str | None = None) -> None:
        super().__init__(self.public_message if message is None else message)


class DomainError(SignalsError):
    """Business-rule failures."""


class InvalidArchiveState(DomainError):
    code = "resource_conflict"
    public_message = "The operation conflicts with the resource's current state."
```

```python
# application/errors.py
from signals.domain.errors import SignalsError

class ApplicationError(SignalsError):
    code = "application_error"
    public_message = "The operation could not be completed."

class AuthenticationRequired(ApplicationError):
    code = "authentication_required"
    public_message = "Authentication is required."

class InvalidCredentials(AuthenticationRequired):   # same 401 for every login failure
    code = "invalid_credentials"
    public_message = "The provided credentials are incorrect."

class PermissionDenied(ApplicationError): ...
class VolcanoNotFound(ApplicationError): ...
class ResourceConflict(ApplicationError): ...
class DatabaseAlreadySeeded(ResourceConflict): ...
class StorageUnavailable(ApplicationError):
    code = "service_unavailable"
    public_message = "Archive storage is temporarily unavailable."
class PersistenceUnavailable(ApplicationError): ...   # code "service_unavailable"
class CacheUnavailable(ApplicationError): ...         # code "service_unavailable" (cache module)
```

- `str(exc)` is the diagnostic text (defaults to `public_message`); responses use `public_message` only.
- Domain errors never import from `application`.
- Group outage-type errors under one public `code` (`service_unavailable`) while keeping distinct classes for logging and retry decisions.

## Narrow Translation in Adapters

```python
try:
    result = await session.execute(statement)
except OperationalError as exc:
    raise PersistenceUnavailable("Recognized database connectivity failure") from exc

return result.scalar_one_or_none()   # the service decides whether None means "not found"
```

- Inspect the driver condition (error code/class) before translating: not every `OperationalError` is transient, and only known constraint violations become `ResourceConflict`; unknown integrity failures stay server errors.
- Do not infer client errors or outages from arbitrary `ValueError`, `OSError`, or database exceptions.
- Preserve causes with `raise ... from exc`; do not log in adapters.

## HTTP Status Mapping

Resolved by walking the exception's MRO:

```python
STATUSES: dict[type, int] = {
    AuthenticationRequired: 401,      # InvalidCredentials, InvalidToken inherit
    PermissionDenied: 403,
    ArchiveNotFound: 404, UserNotFound: 404, VolcanoNotFound: 404, JobNotFound: 404, UploadNotFound: 404,
    ResourceConflict: 409,            # DatabaseAlreadySeeded inherits
    InvalidArchiveState: 409,         # domain error
    InvalidPassword: 422,
    StorageUnavailable: 503, PersistenceUnavailable: 503,
    AuthenticationUnavailable: 503, CacheUnavailable: 503,
}

def resolve_status(exc: Exception) -> int:
    return next((STATUSES[cls] for cls in type(exc).__mro__ if cls in STATUSES), 500)
```

| Exception | Status | Public code |
|---|---|---|
| `AuthenticationRequired` family | 401 | `authentication_required`, `invalid_credentials`, `invalid_token` |
| `PermissionDenied` | 403 | `permission_denied` |
| `*NotFound` | 404 | `<resource>_not_found` |
| `ResourceConflict`, `InvalidArchiveState` | 409 | `resource_conflict` |
| `InvalidPassword` | 422 | `invalid_password` |
| `StorageUnavailable`, `PersistenceUnavailable`, `AuthenticationUnavailable`, `CacheUnavailable` | 503 | `service_unavailable` |
| Base `ApplicationError` | 500 | `application_error` |
| Unclassified `DomainError` / unexpected exception / response-validation failure | 500 | `internal_error` |

Request validation uses its own 422 contract. Response validation is a server contract failure (500).

## CLI Failure Policy

- Known `<App>Error` and recognized library errors → `click.ClickException` with a safe message (red) and nonzero exit.
- Unexpected exceptions → log with traceback once in the group's `invoke`, then re-raise.
- `click.Abort` and `Exit` pass through untouched.
- With `APP_DEBUG` on, also log `ClickException`s with their causes.

## Worker Failure Policy *(only when `fastapi-jobs-outbox` is adopted)*

| Failure | Action |
|---|---|
| Invalid content | Mark failed with a safe code; no automatic retry |
| Permanent authorization or state failure | Mark failed; no retry |
| Recognized temporary storage/database failure | Retry with bounded delay and attempts |
| Unexpected programming failure | Record failure, log traceback, surface for investigation |
| Cooperative cancellation | Record at a safe checkpoint and propagate |

Details live in `fastapi-jobs-outbox`.
