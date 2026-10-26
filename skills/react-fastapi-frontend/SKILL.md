---
name: "react-fastapi-frontend"
description: "Use when scaffolding, extending, reviewing, or refactoring a React + Vite + TypeScript frontend for a FastAPI backend with TanStack Router, TanStack Query, Tailwind v4, typed API clients, and feature-based architecture."
metadata:
  skill-author: Martanto
---

# React + Vite frontend for FastAPI

Build and review feature-based React frontends for FastAPI. Shared building blocks live at the top of `src/`; domain code lives in `features/`; routes, layouts, and pages stay thin. Prefer TanStack Router for routing and TanStack Query for server state. Custom hooks are the controller layer; do not add a `controllers/` folder.

## Overview

This skill defines frontend boundaries, typed FastAPI integration, TanStack Router conventions, authentication and runtime configuration defaults, testing practices, and a review checklist. It supports both new Vite applications and incremental work in existing applications.

When working in an existing project, inspect its package versions, router, API client, TypeScript configuration, ESLint rules, and authentication flow first. Preserve working conventions and equivalent existing libraries unless a stated security, correctness, or boundary rule requires a change. Do not introduce every package in this skill merely because it is listed.

## When to Use This Skill

Invoke this skill when the user asks to scaffold, extend, review, refactor, or organize a React + Vite + TypeScript frontend that consumes a FastAPI backend.

- Use it for feature folders, typed API calls, TanStack Router routes and guards, TanStack Query hooks, runtime configuration, frontend testing, and import boundaries.
- Prefer TanStack Router's file-based or code-based route tree for new work.
- Do not use it for Next.js, Remix, Vue, backend-only FastAPI work, Tailwind v3 configuration, or replacing an established architecture without a migration request.

## Reference Files

- `references/implementation.md`: API client, TanStack Router, runtime configuration, authentication, testing, accessibility, workers, charts, performance, and review rules.

## Stack

React + TypeScript, Vite, Tailwind CSS v4 (`@tailwindcss/vite`, no `tailwind.config.js`), TanStack Router (file-based or code-based route tree), TanStack Query (server state), Zustand (client state), Zod (environment validation), shadcn/ui, Comlink (workers), ECharts (charts). Backend lives in a sibling `backend/` folder.

## Directory layout

```
frontend/
├── public/                 # fixed-URL files only: favicon, robots.txt, config.json, data/
├── vite.config.ts          # react + tailwind plugins, @ alias, /api proxy
├── eslint.config.js        # filename + import-boundary rules
└── src/
    ├── main.tsx
    ├── app/                # App.tsx, providers.tsx, router.tsx, routeTree.gen.ts, guards/
    ├── config/             # env.ts (Zod), constants.ts
    ├── layouts/            # RootLayout.tsx, DashboardLayout.tsx … render <Outlet/>
    ├── routes/             # page components; route definitions may be file-based or in app/router.tsx
    ├── features/<name>/    # api.ts, keys.ts, hooks.ts, <name>.types.ts,
    │                       # components/, assets/, index.ts (public API)
    ├── components/
    │   ├── ui/             # shadcn primitives (kebab-case files)
    │   ├── charts/         # echarts.ts (tree-shaken), EChart.tsx, chartTheme.ts
    │   └── common/         # DataTable, ErrorBoundary, Spinner
    ├── lib/
    │   ├── api/            # client.ts, interceptors.ts, errors.ts, backend.ts, external/
    │   ├── realtime/       # socket.ts (WebSocket, reconnect)
    │   ├── time.ts         # UTC helpers
    │   └── utils.ts        # cn()
    ├── hooks/              # global, domain-free hooks
    ├── stores/             # Zustand, client-only state
    ├── workers/            # *.worker.ts, Comlink
    ├── types/              # api.d.ts (generated), *.types.ts
    ├── mocks/              # MSW server, handlers, and test data
    ├── locales/            # id.json, en.json
    ├── assets/             # imported images, icons, fonts
    └── styles/             # globals.css, theme.css (@theme), base.css
```

## Dependency direction

`app → layouts/routes → features → components → lib → config`. `components/`, `lib/`, `hooks/`, `config/`, and `types/` never import from `features/`, `routes/`, `layouts/`, or `app/`. A feature imports another feature only through that feature's `index.ts`. Use barrels only at feature roots. Route files may import feature public APIs; shared code remains domain-free.

## Filename rules

| File type            | Convention              | Example                                     |
| -------------------- | ----------------------- | ------------------------------------------- |
| Component            | `PascalCase.tsx`        | `StationCard.tsx`                           |
| Page                 | `PascalCase` + `Page`   | `StationDetailPage.tsx`                     |
| Layout               | `PascalCase` + `Layout` | `DashboardLayout.tsx`                       |
| shadcn primitive     | `kebab-case.tsx`        | `button.tsx`                                |
| Hook                 | `useX.ts`               | `useDebounce.ts`                            |
| Feature files        | fixed names             | `api.ts`, `keys.ts`, `hooks.ts`, `index.ts` |
| Guard                | `requireX.ts`           | `requireAuth.ts`                            |
| Store                | `xStore.ts`             | `authStore.ts`                              |
| Worker               | `camelCase.worker.ts`   | `waveform.worker.ts`                        |
| Types                | `camelCase.types.ts`    | `stations.types.ts`                         |
| Test                 | source + `.test`        | `StationCard.test.tsx`                      |
| CSS, assets, folders | `kebab-case`            | `station-marker.svg`, `seismic-events/`     |
| Constants (in file)  | `UPPER_SNAKE_CASE`      | `MAX_ZOOM`                                  |

The filename matches the main export. Named exports everywhere except lazy pages. Use `.tsx` only for files with JSX. Never rename by letter case alone (use `git mv` in two steps).

Enforce with `eslint-plugin-check-file`:

```js
"check-file/filename-naming-convention": ["error", {
  "src/{app,layouts,routes}/**/*.tsx": "PASCAL_CASE",
  "src/features/**/components/*.tsx": "PASCAL_CASE",
  "src/components/{common,charts}/*.tsx": "PASCAL_CASE",
  "src/components/ui/*.tsx": "KEBAB_CASE",
  "src/{app,config,hooks,lib,stores,types,workers}/**/*.ts": "CAMEL_CASE",
}, { ignoreMiddleExtensions: true }],
"check-file/folder-naming-convention": ["error", { "src/**/": "KEBAB_CASE" }],
```

And import boundaries with ESLint's built-in `no-restricted-imports` (patterns `@/features/*/*` everywhere; plus `@/features/*`, `@/routes/*`, `@/layouts/*`, `@/app/*` inside shared folders).

## Packages

Start: `npm create vite@latest frontend -- --template react-ts`, then:

```bash
npm i @tanstack/react-router @tanstack/react-query zustand zod \
  tailwindcss @tailwindcss/vite \
  clsx tailwind-merge class-variance-authority lucide-react tw-animate-css comlink echarts
npm i -D @types/node eslint-plugin-check-file openapi-typescript \
  @tanstack/router-plugin \
  vitest @testing-library/react jsdom msw
npx shadcn@latest init
```

Optional: `openapi-fetch` (typed FastAPI client), `@tanstack/react-router-devtools`, `@tanstack/react-query-devtools`, `@testing-library/jest-dom`, `@testing-library/user-event`, `prettier` + `prettier-plugin-tailwindcss`, `husky` + `lint-staged`, `rollup-plugin-visualizer`, `react-i18next`.

Do not upgrade unrelated dependencies during feature work. Follow versions already present in the repository unless the task explicitly includes an upgrade.

## Key configuration

```ts
// vite.config.ts
plugins: [react(), tailwindcss(), tanstackRouter()],
resolve: { alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) } },
server: { proxy: { "/api": "http://localhost:8000" } },
```

For file-based routing, configure the TanStack Router Vite plugin and generate `routeTree.gen.ts`; do not hand-edit generated output. For code-based routing, define and export the route tree from `app/router.tsx`. Render it with `RouterProvider`. Use `beforeLoad`, `loader`, `pendingComponent`, `errorComponent`, and `notFoundComponent` for guards and route states.

```css
/* styles/globals.css */
@import "tailwindcss";
@import "./theme.css"; /* @theme tokens, @font-face */
@import "./base.css";
@custom-variant dark (&:where(.dark, .dark *));
```

```ts
// config/env.ts — the only place that reads import.meta.env
export const env = z
  .object({
    VITE_API_URL: z.string().default("/api"),
  })
  .parse(import.meta.env);
```

`tsconfig.json`: `"strict": true`, `"noUncheckedIndexedAccess": true`.

Types from FastAPI: `npx openapi-typescript http://localhost:8000/openapi.json -o src/types/api.d.ts`.

## Where things go

- **Backend calls:** `lib/api/backend.ts` → consumed in `features/<name>/api.ts` → wrapped by hooks in `hooks.ts`. Pages never call `fetch`.
- **External public APIs:** one client per service in `lib/api/external/`, built from `createClient()`.
- **APIs needing a key, blocked by CORS or rate-limited:** proxy through FastAPI (`app/services/`). Never put secrets in `VITE_*`.
- **Middleware:** route guards as TanStack Router `beforeLoad`/`loader` functions (`app/guards/`), fetch interceptors (`lib/api/interceptors.ts`), and route-level pending/error/not-found components.
- **Settings:** build-time values in `config/env.ts`; optional per-deployment values in `public/config.json`, loaded and Zod-validated before rendering. Define precedence explicitly; malformed required runtime configuration must not silently fall back.
- **Assets:** imported in code → `src/assets/` (or `features/<name>/assets/`); fixed URL → `public/`; large or changing data → FastAPI.
- **Auth:** prefer httpOnly cookies set by FastAPI, not `localStorage`; include credentials and define CSRF protection for state-changing requests.
- **Server state** stays in TanStack Query; Zustand only for client state. Live streams go through `lib/realtime/`, not Query.
- **Time:** UTC everywhere, epoch seconds as Float64; local time only for display via `lib/time.ts`.

## Workflow: adding a feature

1. Create `src/features/<kebab-name>/` with `api.ts`, `keys.ts`, `hooks.ts`, `<name>.types.ts`, `components/`, `index.ts`.
2. Write fetch functions in `api.ts` using `backend` (types from `api.d.ts`).
3. Add a query-key factory in `keys.ts`:
   ```ts
   export const stationKeys = {
     all: ["stations"] as const,
     detail: (id: string) => [...stationKeys.all, "detail", id] as const,
   };
   ```
4. Write hooks in `hooks.ts` (`useQuery` / `useMutation`, invalidate with the key factory). Split into `queries.ts` and `mutations.ts` past ~200 lines.
5. Build feature UI in `components/` using `components/ui` and `cn()` + `cva`; colors and fonts only from `@theme` tokens.
6. Export the public surface from `index.ts`.
7. Add a thin `*Page.tsx` in `routes/` that calls the hooks; register it in the TanStack Router route tree with a lazy route component, inside the right layout, with `beforeLoad`/`loader` guards if needed. Regenerate `routeTree.gen.ts` when using file-based routing.
8. Add loading, empty, error, retry, disabled/pending, and accessible interaction states.
9. Add colocated `*.test.tsx` with MSW handlers in `src/mocks/`; test query, mutation, guard, and error behavior where applicable.
10. Regenerate `api.d.ts` if backend schemas changed.

## Review checklist

- [ ] No `fetch` or `import.meta.env` outside `lib/api` / `config`
- [ ] New routes use TanStack Router; guards use `beforeLoad`/`loader`
- [ ] No deep imports into another feature
- [ ] No API data copied into Zustand
- [ ] API client propagates `AbortSignal`, credentials, typed errors, and non-JSON failures
- [ ] Runtime configuration precedence and startup failure behavior are explicit
- [ ] Authentication does not persist tokens or sensitive data in browser storage
- [ ] No hardcoded hex colors; no long `@apply`
- [ ] Filenames follow the table; ESLint passes
- [ ] Every data-driven view has loading, empty, error, retry, and accessible states
- [ ] Heavy processing in `workers/`, not components
- [ ] OpenAPI generation is reproducible and `api.d.ts` is current
- [ ] CI: `typecheck` → `lint` → `test` → `build` → generated API diff check

When reviewing an existing project, recommend incremental changes. Do not perform a broad architecture rewrite unless the user requests one.
