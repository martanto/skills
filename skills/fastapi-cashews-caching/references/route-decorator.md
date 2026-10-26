# Shared Instance, Decorator, and Wiring

## Shared instance and store builder

```python
# infrastructure/cache/__init__.py
cache = Cache(name="signals")
"""Shared cashews instance. Route decorators bind to it at import time; build_cache configures its backend."""

CACHE_STORE_ERRORS = (CacheBackendInteractionError, OSError, sqlite3.Error, Timeout)
"""Redis errors (wrapped by cashews) plus the file, SQLite, and lock errors the disk backend passes through."""


def build_cache(settings: Settings) -> Cache:
    if settings.cache_store == "redis":
        cache.setup(
            f"redis://{settings.redis_host}:{settings.redis_port}/{settings.redis_db}",
            password=settings.redis_password.get_secret_value() or None,
            suppress=False,                      # raise instead of silently missing
        )
    else:
        cache.setup("disk://", directory=str(settings.storage_dir / "cache"))
    # cashews memoizes the tags backend per instance; a reconfigured cache would keep the old one.
    Cache._get_tags_backend.cache_clear()
    return cache
```

`CACHE_STORE_ERRORS` is the single tuple used by the decorator and the CLI to recognize store failures. Do not catch broader exceptions.

## Container

```python
@dataclass(frozen=True, slots=True)
class Container:
    cache: Cache
    ...
    async def aclose(self) -> None:
        await self.cache.close()
        await self.engine.dispose()

# in build_container(settings):
cache = build_cache(settings)
```

`build_container` configures the cache and every entry point closes it through `Container.aclose()`. Route decorators never configure the store.

## Route decorator

`entrypoints/api/cache.py` wraps cashews' decorator to (a) inject the container as a FastAPI dependency so the TTL comes from `settings.cache_ttl_seconds`, (b) pass endpoint errors through untouched, and (c) map store failures to `CacheUnavailable`.

```python
CONTAINER_PARAMETER = "_container"      # keyword the decorator adds to the route signature
LIFETIME_PARAMETER = "lifetime"         # carries the TTL into cashews, which reads it as a callable


class _EndpointError(Exception):
    """Carries an endpoint failure through cashews so it is not mistaken for a store failure."""
    def __init__(self, error): super().__init__(str(error)); self.error = error


def _lifetime(**arguments) -> int:
    return arguments[LIFETIME_PARAMETER]


def cache(*, key: str, tags: Sequence[str] = (), sort: Sequence[str] = ()):
    def decorate(endpoint):
        signature = inspect.signature(endpoint)
        response_model = signature.return_annotation
        if not (inspect.isclass(response_model) and issubclass(response_model, BaseModel)):
            raise TypeError("A cached route must return a pydantic model.")

        async def stored(*, lifetime: int, **arguments):
            del lifetime                              # only cashews reads it, to set the TTL
            try:
                return await endpoint(**arguments)
            except Exception as exc:
                raise _EndpointError(exc) from exc    # keep endpoint errors out of store-error handling

        # cashews builds the key from the function signature: route parameters plus lifetime.
        stored.__signature__ = signature.replace(parameters=[
            *signature.parameters.values(),
            inspect.Parameter(LIFETIME_PARAMETER, inspect.Parameter.KEYWORD_ONLY, annotation=int),
        ])
        cached = shared_cache(ttl=_lifetime, key=key, tags=tuple(tags))(stored)

        @functools.wraps(endpoint)
        async def wrapper(**kwargs):
            container: Container = kwargs.pop(CONTAINER_PARAMETER)
            lifetime = container.settings.cache_ttl_seconds
            for name in sort:                          # order-insensitive list args share one entry
                if kwargs.get(name) is not None:
                    kwargs[name] = sorted(kwargs[name], key=_sort_value)
            try:
                return await cached(**{LIFETIME_PARAMETER: lifetime}, **kwargs)
            except _EndpointError as failure:
                raise failure.error from None
            except CACHE_STORE_ERRORS as exc:
                raise CacheUnavailable() from exc

        # FastAPI reads the route signature through __signature__; add the container dependency.
        wrapper.__signature__ = signature.replace(parameters=[
            *signature.parameters.values(),
            inspect.Parameter(CONTAINER_PARAMETER, inspect.Parameter.KEYWORD_ONLY,
                              annotation=Annotated[Container, Depends(get_container)]),
        ])
        return wrapper
    return decorate
```

Behavior to preserve:

- The `lifetime` is part of the signature cashews sees but is not part of the key template; the key uses only the template.
- Values are pickled pydantic models, so `model_fields_set` is identical on hit and miss.
- The endpoint receives the sorted lists when `sort=` is used.
- `_sort_value` uses an enum's `.value` when present, else `str(item)`.

## CLI

```python
@click.group()
def cache() -> None:
    """Manage cached read data."""

@cache.command()
@click.option("--tag", required=True, help="Tag whose entries to delete, such as volcanoes.")
def clear(tag: str) -> None:
    settings = load_settings()
    asyncio.run(_forget(settings, tag))
    output.echo(f"Cleared cache entries tagged {tag!r}.")

async def _forget(settings, tag):
    container = build_container(settings)
    try:
        await container.cache.delete_tags(tag)
    except CACHE_STORE_ERRORS as exc:
        raise output.error(CacheUnavailable.public_message) from exc
    finally:
        await container.aclose()
```

cashews does not return how many entries were removed, so the command reports success, not a count. Register the group on the CLI (`cli.add_command(cache)`).

## Error mapping

`CacheUnavailable(ApplicationError)` with `code = "service_unavailable"` and status 503 (see `fastapi-error-handling`).
