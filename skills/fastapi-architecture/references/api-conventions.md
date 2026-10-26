# API Conventions

## Application Builder

The app is a `FastAPI` subclass with a fluent builder, so tests and variants can configure independent instances:

```python
class Application(FastAPI):
    def __init__(self, settings: Settings) -> None:
        is_local = settings.app_env == "local"
        super().__init__(
            title=settings.app_name,
            debug=False,                                   # never True: it bypasses JSON error handlers
            docs_url="/docs" if is_local else None,
            redoc_url=None,
            openapi_url="/openapi.json" if is_local else None,
            lifespan=create_lifespan(settings),
            middleware=[COMPRESSION_MIDDLEWARE],           # gzip, excluding binary types
        )
        self.settings = settings
        self.outer_middleware = (*DEFAULT_MIDDLEWARES, *protection)
        register_exception_handlers(self, settings)        # before routers

    def build_middleware_stack(self) -> ASGIApp:
        stack = super().build_middleware_stack()
        for middleware in reversed(self.outer_middleware):
            stack = middleware.cls(stack, *middleware.args, **middleware.kwargs)
        return stack

    @classmethod
    def configure(cls, settings: Settings | None = None) -> Self: ...
    def with_middleware(self, *middlewares, outer: bool = False) -> Self: ...
    def with_routing(self, *routers, prefix: str = "") -> Self: ...   # defaults to v1 routers; idempotent
    def create(self) -> Self: return self


app = Application.configure().with_middleware().with_routing().create()
```

- `with_middleware` / `with_routing` raise `RuntimeError` once the stack has been built.
- `outer=True` wraps FastAPI's whole stack including its server-error boundary (needed for CORS on unhandled errors).
- Serve with `uvicorn <app>.entrypoints.api.app:app`. TLS and redirects belong to the reverse proxy.

### Middleware order (outermost first)

1. `RequestIdMiddleware` (pure ASGI): assigns `scope["state"]["request_id"]`, adds `X-Request-ID` to every response.
2. `TrustedHostMiddleware` (omitted when hosts are `*`): HTTP 400 for untrusted `Host`.
3. `BodyLimitMiddleware`: HTTP 413 above `app_max_body_bytes`.
4. FastAPI's `ServerErrorMiddleware` / exception middleware, then user middleware, then `GZipMiddleware` (excluding `application/octet-stream`, zip, and other already-compressed or binary types).

Use pure ASGI middleware for anything that must not swallow exceptions or buffer bodies. Middleware never wraps response bodies.

## Secure-by-Default Routing

```python
# api/v1/router.py
router = APIRouter(prefix="/api/v1", dependencies=[Depends(get_principal)])
"""Versioned routes that require a bearer access token unless stated otherwise."""

public_router = APIRouter(prefix="/api/v1")
"""Add a route here only when it must work without a token, such as login or liveness."""

router.include_router(auth.protected_router)
router.include_router(volcanoes.router)
public_router.include_router(auth.public_router)
```

New feature routers are included on `router`. Both routers are mounted by `with_routing()`.

## Authentication and Permissions

| Level | Responsibility |
|---|---|
| Dependency `get_principal` (on the protected router) | Resolve bearer token to a `Principal`; store it in `request.state.principal` |
| `require_permission(*perms)` dependency | Enforce endpoint permissions |
| Application service | Enforce ownership, resource state, business policy |

```python
bearer = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login", auto_error=False)  # errors use our contract

async def get_principal(request: Request, token: Annotated[str | None, Depends(bearer)],
                        authentication: Annotated[AuthenticationService, Depends(get_authentication)]) -> Principal:
    if not token:
        raise AuthenticationRequired()
    principal = await authentication.authenticate(token)
    request.state.principal = principal
    return principal

CurrentPrincipal = Annotated[Principal, Depends(get_principal)]

def require_permission(*permissions: str):
    async def dependency(principal: CurrentPrincipal) -> Principal:
        authorize(principal, *permissions)      # application/auth/authorization.py
        return principal
    return dependency
```

```python
@router.get("/archives", dependencies=[Depends(require_permission("archives:read"))])
```

- `authorize()` lives in the application layer so HTTP, CLI, and workers share it; super administrators pass every check.
- `OAuth2PasswordBearer(auto_error=False)` documents the scheme in OpenAPI while letting `AuthenticationRequired` produce the standard envelope and `WWW-Authenticate: Bearer`. Use it when the app has a login endpoint (`tokenUrl`); without one, use `HTTPBearer(auto_error=False)` the same way.
- `401` = missing/invalid credentials; `403` = insufficient permission. Login failures use one error (`InvalidCredentials`) for unknown email, wrong password, and inactive accounts alike.
- Store refresh tokens only as hashes; revoke on use or logout. Require `APP_KEY` of at least 32 characters; without it raise `AuthenticationUnavailable` (503).
- Permissions are `resource:action` strings (`archives:read`, `users:manage`) grouped into roles seeded from data files. Built-in role codes referenced by rules live in `domain/auth/access.py`.
- Never persist bearer tokens in job payloads (see `fastapi-jobs-outbox`).

## Response Envelopes

Single resource:

```json
{"data": {"id": "upload-123", "status": "pending"}}
```

```python
T = TypeVar("T")

class ResourceResponse(BaseModel, Generic[T]):
    data: T

class ServerStatusResponse(ResourceResponse[ServerStatus]):   # named subclass => clean OpenAPI name
    pass
```

Pagination *(specified; add when a collection needs it)*:

```json
{
  "data": [{"id": 1}],
  "links": {"first": "…?page=1", "last": "…?page=1", "prev": null, "next": null},
  "meta": {"current_page": 1, "from": 1, "last_page": 1, "path": "…", "per_page": 15, "to": 1, "total": 1}
}
```

```python
class PaginationMeta(BaseModel):
    current_page: int
    from_: int | None = Field(default=None, serialization_alias="from")
    last_page: int
    path: str
    per_page: int
    to: int | None = None
    total: int

class PaginatedResponse(BaseModel, Generic[T]):
    data: list[T]
    links: PaginationLinks
    meta: PaginationMeta
```

- Keep filters and sorting in `links`; order deterministically; cap `per_page`; empty results use `last_page: 1`, `from`/`to: null`.
- FastAPI serializes aliases by default; use `model_dump(by_alias=True)` when serializing manually.
- Use `response_model_exclude_unset=True` when optional sections appear only on request (for example `?with=nearest_cities`), and construct the schema so unrequested fields stay unset.
- Downloads, streams, `204`, and protocol endpoints (TUS) keep their own formats.
- Document each route with `summary` and `description` for OpenAPI.

## Mapping Application Results to Schemas

Services return application DTOs. The router layer maps them with small functions (private helpers in the router module while few; a `resources/` module when several routers share them):

```python
def _list_item(summary: VolcanoSummary) -> VolcanoListItem:
    return VolcanoListItem(id=summary.id, **asdict(summary.volcano), ...)
```

Do not return ORM objects or application DTOs directly from routes.

## Request Lifecycle

```text
Client → Reverse proxy
  → RequestId → TrustedHost → BodyLimit → ServerError boundary → GZip
  → Route matching (/api/v1)
  → Dependencies: get_principal, require_permission, service resolution (interleaved with Pydantic validation)
  → Router function
  → Application service → authorization on the loaded resource
  → Repository operations inside the unit of work → commit or rollback
  → DTO → schema mapping
  → Response model validation and serialization
  → Middleware adds headers → Client
```

Errors leave at the point of failure: the unit of work rolls back, the exception propagates to the registered handler, which logs once and renders the contract. See `fastapi-error-handling`. For streaming responses, distinguish time-to-headers from total transfer in access metrics and manage resource lifetimes explicitly.
