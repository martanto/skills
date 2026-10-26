# Stores, Invalidation, Trust, and Testing

## Store selection

| `CACHE_STORE` | cashews backend | Location | Use when |
|---|---|---|---|
| `file` (default) | `disk` | `STORAGE_DIR/cache`, shared by API and CLI processes on one machine | Single host; no Redis desired |
| `redis` | `redis` | `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`, `REDIS_PASSWORD` | Several hosts share one cache |

Settings:

```python
cache_store: Literal["file", "redis"] = "file"
cache_ttl_seconds: int = Field(default=86400, ge=1)
redis_host: str = "127.0.0.1"
redis_password: SecretStr = SecretStr("")      # empty disables authentication
redis_port: int = Field(default=6379, ge=1, le=65535)
redis_db: int = Field(default=0, ge=0)
# validator: redis_host must be non-blank when cache_store == "redis"
```

Redis settings are shared with the jobs module when both are adopted.

## Invalidation

Tags are the unit of invalidation. Every entry of a group carries the group's tag.

```bash
uv run signals cache clear --tag volcanoes
```

- A new read route depending on the same data reuses the tag constant, so the existing command invalidates it.
- Clear the relevant tag after seeders, imports, and any command or job that changes the underlying data; say so in the command's output or docs.
- With the Redis store, clearing fails loudly when Redis is down (`suppress=False`), reported as `CacheUnavailable`.

## Trust boundary

cashews serializes values with pickle. Anyone who can write to the cache directory or the Redis keyspace can execute code when an entry is read.

- Limit `STORAGE_DIR/cache` to the service account.
- Run Redis on a private network with authentication; never expose it publicly.
- Never cache values built from untrusted input without validating them first.

## Testing

Unit tests (decorator, `mem://`):

```python
@pytest_asyncio.fixture(autouse=True)
async def memory_cache():
    shared_cache.setup("mem://")
    yield shared_cache
    await shared_cache.close()

def _container(ttl=86400):
    return SimpleNamespace(settings=SimpleNamespace(cache_ttl_seconds=ttl))

async def test_miss_calls_the_endpoint_and_hit_skips_it():
    calls = []
    route = _item_route(calls)                       # @cache(key="item:{name}", tags=("items",))
    await route(name="a", _container=_container())
    await route(name="a", _container=_container())
    assert calls == ["a"]
```

Cases to cover: miss then hit; different arguments → different entries; hit preserves `model_fields_set`; dependencies stay out of the key; `sort=` shares entries across permutations; endpoint errors are not cached and re-raise unchanged; store errors become `CacheUnavailable`; a non-pydantic return annotation raises `TypeError`.

Store tests:

```python
def test_file_store_keeps_entries_under_storage_and_clears_by_tag(tmp_path):
    settings = Settings(_env_file=None, storage_dir=tmp_path, cache_store="file")
    async def round_trip():
        store = build_cache(settings)
        await store.set("volcanoes:index", "[]", expire=3600, tags=("volcanoes",))
        await store.set("other", "kept", expire=3600, tags=("other",))
        await store.delete_tags("volcanoes")
        values = await store.get("volcanoes:index"), await store.get("other")
        await store.close()
        return values
    assert asyncio.run(round_trip()) == (None, "kept")

def test_redis_store_is_configured_without_connecting():
    store = build_cache(Settings(_env_file=None, cache_store="redis", redis_host="cache.internal"))
    assert store.is_setup()
```

Integration tests run the disk store and a live Redis (from `.env.testing`), clearing the tag before each test so Redis state cannot leak. Skip Redis tests when the variable is unset.
