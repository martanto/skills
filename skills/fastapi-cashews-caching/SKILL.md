---
name: fastapi-cashews-caching
description: "Use when adding, extending, or reviewing read-through response caching in a layered FastAPI backend with cashews: shared Cache instance, disk or Redis store selected by settings, a route decorator that caches pydantic responses with explicit keys and tags, tag-based invalidation from the CLI, cache-unavailable error mapping, and pickle trust-boundary rules."
metadata:
  skill-author: Martanto
---

# FastAPI Read-Through Caching with cashews

Cache expensive, read-mostly FastAPI responses with cashews, keyed explicitly, invalidated by tag, and safe when the store fails.

## Overview

This is an **opt-in module** of the `fastapi-architecture` family. Add it only when the user asks for caching or a measured read hot spot justifies it.

- Use [cashews](https://github.com/Krukov/cashews). Do not write custom cache stores or generic decorators.
- One shared `Cache` instance lives in `infrastructure/cache/__init__.py`; `build_cache(settings)` configures its backend; the container owns and closes it.
- Caching happens at the **API route**, not in application services, so services stay transport-independent and always return fresh data.
- Routes use an `@cache(key=..., tags=...)` decorator (in `entrypoints/api/cache.py`) that caches pydantic response models for `CACHE_TTL_SECONDS`.
- Entries are cleared by tag with `uv run <app> cache clear --tag <tag>`.
- Store selection: `CACHE_STORE=file` (cashews disk backend under `STORAGE_DIR/cache`, default) or `redis`.

Dependency: `uv add "cashews[diskcache,redis]"`. `signals` is the example application name.

## When to Use This Skill

Invoke this skill when the user asks to cache API responses, add or change cache keys/tags/TTL, choose a cache store, clear caches, or review caching code in a FastAPI backend built with this architecture.

Do:

- Cache read-through GET responses that are expensive and tolerate staleness until invalidated.
- Add tags and clear commands for each cached route group.
- Review keys for caller-dependence, staleness, and security.

Do not use it for:

- Caching inside application services or repositories (keep them uncached), or per-request memoization.
- Write-heavy or per-user-private data without caller-in-key design.
- Job queues, locks, or rate limiting (cashews has features for these, but they are out of scope).
- Frontend caching (TanStack Query lives in `react-fastapi-frontend`).
- Projects that have not asked for caching; do not add Redis just for this when the disk store suffices.

## Core Rules

1. The decorator sits **below** `@router.get` and **above** the endpoint function, so the router registers the wrapped function and authentication dependencies still run on cache hits.
2. The route must be annotated to return a pydantic model; the decorator raises `TypeError` at import time otherwise.
3. The key template may reference only the route's request arguments (path, query, body). Never dependencies such as `Request`, `Response`, or services.
4. If the response depends on the caller (permissions, ownership, locale), put the caller in the key.
5. Every entry carries at least one tag, and every write path that makes entries stale has a documented way to clear that tag.
6. Endpoint errors are never cached. Store failures become `CacheUnavailable` (503) with the cause preserved.
7. The Redis backend is configured with `suppress=False` so connection failures raise rather than behave as silent misses.
8. The cache is a pickle trust boundary: restrict write access to the cache directory or Redis keyspace.

## Workflow: Caching a Route

1. Confirm the route returns a pydantic response model and its data is shareable across callers (or add the caller to the key).
2. Choose a tag constant, reused by every route that depends on the same data (`VOLCANO_CACHE_TAG = "volcanoes"`).
3. Add the decorator:

   ```python
   @router.get("/{code}", response_model=VolcanoResponse, response_model_exclude_unset=True)
   @cache(key="volcanoes:show:{code}:{with_}", tags=(VOLCANO_CACHE_TAG,), sort=("with_",))
   async def show_volcano(code: str, volcanoes: Volcanoes,
                          with_: Annotated[list[NearbyPlaceKind] | None, Query(alias="with")] = None) -> VolcanoResponse:
       ...
   ```

   Use `sort=` for list arguments whose order doesn't change the response, so permutations share one entry.
4. Ensure `CacheUnavailable` is mapped to 503 (see `fastapi-error-handling`).
5. Make sure the `cache` CLI group is registered and that data-loading commands (seeders, imports) tell the operator to clear the tag afterward.
6. Test the decorator with `mem://` and the stores with disk and Redis (see `references/store-and-testing.md`).

## Output Expectations

- Provide the shared instance + `build_cache`, the decorator, the CLI command, container wiring, and settings (`cache_store`, `cache_ttl_seconds`, `redis_*`) as needed, using `references/`.
- Show the exact key template and tag for each cached route and why the key is sufficient.
- State TTL, invalidation path, and failure behavior (503 on store failure).
- Mention the pickle trust boundary and who may write to the store.
- Include tests: miss/hit, key isolation, `fields_set` preservation, error not cached, store failure mapping, tag clear.

## Best Practices

- Keep keys readable and namespaced: `<resource>:<action>:{args}`.
- Prefer one tag per data domain; use a second tag only when a subset needs independent invalidation.
- Keep `response_model_exclude_unset=True` consistent across miss and hit: the decorator stores pickled pydantic models so `model_fields_set` survives.
- Read TTL from the request's container settings, not from a constant.
- Choose Redis only when several machines share the API/CLI; the disk store is shared by processes on one machine (API and CLI see the same entries).
- Close the cache in `Container.aclose()`; call `Cache._get_tags_backend.cache_clear()` after reconfiguring the shared instance so tag bookkeeping follows the new backend.
- Make cache-clearing a CLI command (`cache clear --tag`), not an HTTP endpoint, unless authorization for it is designed.

## Common Mistakes

- Putting `@cache` above `@router.get` (the router registers the unwrapped function).
- Using `Request`/`Response`/service parameters inside the key template.
- Caching responses that vary by caller without the caller in the key.
- Caching routes that return dicts, lists, or `Response` objects instead of pydantic models.
- Forgetting tags, so there is no way to invalidate.
- Treating a Redis outage as a cache miss (silent fallback) or letting cashews errors surface as 500.
- Caching inside services so CLI and workers read stale data.
- Letting untrusted users write to the cache directory or an unauthenticated, publicly reachable Redis.
- Hand-rolling TTL/stampede/serialization logic cashews already provides.
- Leaving the shared instance pointed at a previous test's backend (`mem://` setup without `close()`).

## Reference Files

- `references/route-decorator.md`: Shared instance, `build_cache`, the full route decorator (container injection, endpoint-error passthrough, `sort`), container and CLI wiring.
- `references/store-and-testing.md`: Store table, settings, invalidation, trust boundary, and unit/integration test patterns.

## Additional Resources

- cashews: https://github.com/Krukov/cashews
- cashews docs (tags, TTL, backends): https://github.com/Krukov/cashews#readme
- diskcache: https://grantjenks.com/docs/diskcache/
- Redis security: https://redis.io/docs/latest/operate/oss_and_stack/management/security/
- Python pickle security note: https://docs.python.org/3/library/pickle.html
