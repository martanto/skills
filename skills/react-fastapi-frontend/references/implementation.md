# Implementation reference

Use these rules when the main skill needs more detail. Adapt examples to the versions already installed in the project.

## TanStack Router

- Prefer `@tanstack/react-router` for new applications.
- Choose file-based routing for larger applications and code-based routing for small applications or existing code-based trees.
- File-based routes should generate `routeTree.gen.ts`; do not hand-edit generated output.
- Put authentication and prerequisite checks in `beforeLoad` or a route loader, not in render-time redirects.
- Use route-level `pendingComponent`, `errorComponent`, and `notFoundComponent`.
- Preserve safe return paths during authentication redirects; reject external URLs.
- Keep page components thin. Put domain behavior in features.

## API clients and FastAPI

- Keep `fetch` in `lib/api`; feature `api.ts` files call the shared backend client.
- Pass TanStack Query's `signal` to `fetch` so abandoned requests are cancelled.
- Use `credentials: "include"` for cookie authentication.
- Normalize non-2xx responses into a typed error containing status, a safe message, and parsed validation details when available.
- Handle non-JSON error bodies without assuming `response.json()` succeeds.
- Define timeout behavior and do not silently retry non-idempotent mutations.
- If cookies authenticate mutations, document and implement the backend's CSRF strategy.
- Never expose API keys or secrets through `VITE_*` variables.

## OpenAPI generation

- Prefer a checked-in schema or a documented FastAPI URL for reproducibility.
- Commit generated `src/types/api.d.ts` if the project treats generated types as source.
- Add a `generate:api` script and a CI check that fails when generation produces a diff.
- Document schema authentication, nullable fields, date-time representation, enums, and FastAPI validation-error mapping.
- Regenerate types whenever backend schemas change; do not manually patch generated output.

## Runtime configuration

- `config/env.ts` is the only build-time reader of `import.meta.env`.
- If `public/config.json` is used, load it before mounting React and validate it with Zod.
- Define precedence between build-time and runtime values. A common rule is runtime values override build-time defaults.
- A missing or malformed required runtime configuration must show a visible bootstrap error and stop startup; do not silently use a production-inappropriate default.
- Never put credentials, private keys, or access tokens in runtime configuration served to the browser.

## Authentication and state

- Prefer FastAPI-issued httpOnly, secure, same-site cookies over browser-stored tokens.
- Keep the current-user/session request in TanStack Query, not Zustand.
- Clear query caches and client-only session state on logout.
- Handle cross-tab logout if the application supports multiple tabs.
- Zustand is for UI preferences and other client-only state, not a second server cache.
- Live streams belong in `lib/realtime/`; explicitly define reconnect, cleanup, and stale-data behavior.

## Testing

- Configure Vitest with a jsdom environment, a setup file, and `@testing-library/jest-dom`.
- Use `@testing-library/user-event` for interactions.
- Start and stop one MSW server per test suite; keep handlers in `src/mocks/` and override responses per test.
- Wrap query-driven components with a test `QueryClient` configured for deterministic retries.
- Test loading, empty, success, error, retry, mutation-pending, validation, and unauthorized states.
- Test TanStack Router guards and route error components with a memory history or the project's supported router test helper.
- Keep tests close to the source; use integration tests for feature behavior rather than implementation details.

## Accessibility and UX

- Every data-driven view defines loading, empty, error, and retry states.
- Every interactive control has an accessible name and keyboard behavior.
- Dialogs manage focus and restore it on close; route transitions do not strand focus.
- Form fields expose labels, validation messages, and server errors.
- Mutations disable or otherwise protect controls while pending and provide a clear result.
- Do not use color alone to communicate status.

## Workers, charts, and performance

- Create and dispose Comlink workers deliberately; propagate worker errors to the UI.
- Transfer large typed arrays instead of copying them where safe.
- Do not create workers or chart instances during unsupported test or server environments.
- Dispose ECharts instances on unmount, handle resize, and register only the needed renderer/components.
- Lazy-load route-level and heavy visualization code.
- Virtualize large tables and lists, select only needed Zustand state, and set TanStack Query stale/cache times intentionally.
- Use a bundle analyzer when a feature adds a large dependency.

## Import boundaries and review

- A feature may deep-import its own files but uses another feature only through its `index.ts`.
- Shared layers cannot import routes, layouts, app code, or features.
- Routes may import feature public APIs and shared components.
- Add ESLint restrictions for these boundaries and keep test-only exceptions explicit.
- Prefer precise, incremental changes. Do not move unrelated files or replace working libraries during a feature task.
