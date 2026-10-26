# API Error Contracts

## Three Contracts

Selected by exception type, regardless of `Accept`.

**HTTP errors** (`HttpErrorResponse`): framework and explicitly raised `HTTPException`, including routing 404/405.

```json
{"message": "Not Found"}
```

5xx HTTP exceptions always say `"Internal Server Error"`; 4xx use the string `detail` or the status phrase.

**Validation errors**, 422 (`ValidationErrorResponse`):

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "children.0.count": ["This field must be an integer."],
    "query.page": ["This field must be an integer."]
  }
}
```

- Body fields use dotted paths without the `body` prefix; other locations keep `query`, `path`, `header`, `cookie`; a root body error uses `body`. Malformed JSON is 422.
- Messages come from an allowlist keyed by Pydantic error `type` (`missing`, `json_invalid`, `int_parsing`, `int_type`, `string_type`, `bool_parsing`, `extra_forbidden`), with `"This field is invalid."` as fallback. Never echo submitted values, raw validator messages, or context.

**Application and unexpected errors** (`ApplicationErrorResponse`):

```json
{
  "data": null,
  "error": {"code": "permission_denied", "message": "You do not have permission to perform this operation.", "details": null},
  "meta": {"request_id": "server-generated-id"}
}
```

Unexpected exceptions use `<App>Error()` defaults: `internal_error` / "An unexpected error occurred." with status 500.

## Schemas

```python
class HttpErrorResponse(BaseModel): message: str
class ValidationErrorResponse(BaseModel):
    message: str = "The given data was invalid."
    errors: dict[str, list[str]]
class ErrorDetails(BaseModel): code: str; message: str; details: None = None
class ErrorMeta(BaseModel): request_id: str
class ApplicationErrorResponse(BaseModel):
    data: None = None
    error: ErrorDetails
    meta: ErrorMeta

class TraceFrame(BaseModel): file: str; line: int; function: str
class DebugDetails(BaseModel):
    message: str; exception: str; file: str | None; line: int | None; trace: list[TraceFrame]
class DebugApplicationErrorResponse(ApplicationErrorResponse): debug: DebugDetails
class DebugHttpErrorResponse(DebugDetails): ...   # HTTP responses expose debug fields at top level
```

## Handlers and Registration

```python
class ErrorHandlers:
    def __init__(self, settings: Settings) -> None:
        self.debug = settings.app_debug

    @staticmethod
    def report_failure(request, exc, status, code) -> None:
        context = {"request_id": request.state.request_id, "method": request.method,
                   "path": request.url.path,            # no query string
                   "status": status, "code": code}
        bound = logger.bind(**context)
        message = "API failure request_id={request_id} method={method} path={path} status={status} code={code}"
        if status >= 500:
            bound.opt(exception=exc).error(message, **context)    # traceback + causes
        else:
            bound.warning(message, **context)                     # expected 4xx: no traceback

    async def application(self, request, exception):
        status = resolve_status(exception)
        error = exception if isinstance(exception, SignalsError) else SignalsError()
        self.report_failure(request, exception, status, error.code)
        headers = {"WWW-Authenticate": "Bearer"} if isinstance(exception, AuthenticationRequired) else None
        return application_error_response(request, exception, status, debug=self.debug, headers=headers)
```

```python
def register_exception_handlers(app: FastAPI, settings: Settings) -> None:
    handlers = ErrorHandlers(settings)
    app.add_exception_handler(HTTPException, handlers.http)                # starlette.exceptions.HTTPException
    app.add_exception_handler(RequestValidationError, handlers.validation)
    app.add_exception_handler(SignalsError, handlers.application)          # domain + application
    app.add_exception_handler(Exception, handlers.application)             # unexpected -> 500

    for status in (400, 401, 403, 404, 405, 409, 429, 500, 503):
        app.router.responses[status] = {
            "model": application_model | http_model,
            "headers": {"X-Request-ID": {"schema": {"type": "string"}}},
        }
    app.router.responses[422] = {"model": ValidationErrorResponse | http_model, "headers": {...}}
    app.router.responses["default"] = {"model": application_model | http_model, "headers": {...}}
```

- Handlers are bound to the supplied `Settings`; the OpenAPI model unions switch to the debug variants when `app_debug` is on.
- Call `register_exception_handlers` in `Application.__init__` before routers are included.
- Starlette sends the custom unexpected-error response and then re-raises the original exception; keep that behavior for server logs and tests.
- Each handler re-raises when handed the wrong exception type (`if not isinstance(exc, HTTPException): raise exc`).

## Request ID Middleware

Pure ASGI, outermost, so handlers and every response (including server errors) share one ID:

```python
class RequestIdMiddleware:
    def __init__(self, app): self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            await self.app(scope, receive, send); return
        request_id = uuid4().hex
        scope.setdefault("state", {})["request_id"] = request_id

        async def send_with_id(message):
            if message["type"] == "http.response.start":
                MutableHeaders(scope=message)["X-Request-ID"] = request_id
            await send(message)

        await self.app(scope, receive, send_with_id)
```

- IDs are always server-generated (do not trust a client-supplied header).
- Application error `meta.request_id` equals the response header.
- Middleware that returns failures itself (trusted host, body limit) must use the shared response builder and report once.

## Debug Mode

With `Settings.app_debug=True`:

- Application envelopes add `debug` (`message`, `exception`, `file`, `line`, `trace`); HTTP responses expose the same fields at top level; validation responses are unchanged.
- `debug.message` is the real exception text; `error.message` stays the safe public text.
- Frames contain only `file`, `line`, `function` (walk `exc.__traceback__`). Never serialize locals, arguments, source, headers, request data, or settings.
- Without debug, omit every diagnostic field and hide server-failure messages.
- Keep FastAPI's own `debug=False`.

## Middleware and Streaming Failures

- Wrap the entire FastAPI stack (including its server-error boundary) with the request-ID middleware by overriding `build_middleware_stack()`; add CORS as an outer wrapper if browsers need CORS headers on unhandled errors.
- After response headers are sent, a failure cannot become a JSON error. Report it with the request ID and propagate so the server terminates the stream and releases resources. Never append a JSON envelope to a started stream.
- Protocol endpoints (TUS, internal hooks) keep their own error formats.

## Logging

- Configure sinks in lifespan startup; `await logger.complete()` at shutdown.
- Expected 4xx at warning without traceback; 5xx at error with real message, traceback, and cause chain.
- Include request ID, method, path without query, status, public code. Background boundaries add job ID, operation, and attempt.
- Lower layers chain causes only. Sinks use `diagnose=False`. Avoid credentials, upload contents, raw SQL parameters, request bodies, settings dumps.

## Failure Verification List

- A missing resource is a 404, not a 500.
- A denied operation returns 403 and performs no unauthorized write.
- Transaction and commit failures roll back.
- Validation responses omit submitted input.
- Unexpected failures return a safe 500 with a correlation ID matching `X-Request-ID`.
- 401 responses include `WWW-Authenticate: Bearer`.
- Debug fields appear only when `app_debug` is on.
- *(jobs)* Retryable jobs recover without duplicating writes; permanent failures and exhausted retries leave durable terminal states.
- *(uploads)* Duplicate TUS completion callbacks create one logical ingestion job.
