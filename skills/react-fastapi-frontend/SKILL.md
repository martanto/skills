---
name: "react-fastapi-frontend"
description: "Use when scaffolding, extending or reviewing a React + Vite + Tailwind v4 frontend for a FastAPI backend: folder layout, file naming, packages, settings, API clients, guards."
---

# React + Vite frontend for FastAPI

Feature-based structure. Shared building blocks at the top of `src/`, domain code in `features/`. Routes and layouts stay thin. Custom hooks are the controller layer; there is no `controllers/` folder.

## Stack

React + TypeScript, Vite, Tailwind CSS v4 (`@tailwindcss/vite`, no `tailwind.config.js`), React Router (data router), TanStack Query (server state), Zustand (client state), Zod (env validation), shadcn/ui, Comlink (workers), ECharts (charts). Backend lives in a sibling `backend/` folder.

## Directory layout

```
frontend/
├── public/                 # fixed-URL files only: favicon, robots.txt, config.json, data/
├── vite.config.ts          # react + tailwind plugins, @ alias, /api proxy
├── eslint.config.js        # filename + import-boundary rules
└── src/
    ├── main.tsx
    ├── app/                # App.tsx, providers.tsx, router.tsx, guards/
    ├── config/             # env.ts (Zod), constants.ts
    ├── layouts/            # RootLayout.tsx, DashboardLayout.tsx … render <Outlet/>
    ├── routes/             # one *Page.tsx per page, thin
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
    ├── mocks/              # MSW handlers
    ├── locales/            # id.json, en.json
    ├── assets/             # imported images, icons, fonts
    └── styles/             # globals.css, theme.css (@theme), base.css
```

## Dependency direction

`app → layouts/routes → features → components → lib → config`. `components/`, `lib/`, `hooks/`, `config/`, `types/` never import from `features/`, `routes/`, `layouts/` or `app/`. One feature imports another only via its `index.ts`. Barrels only at feature roots.

## Filename rules

| File type | Convention | Example |
| --- | --- | --- |
| Component | `PascalCase.tsx` | `StationCard.tsx` |
| Page | `PascalCase` + `Page` | `StationDetailPage.tsx` |
| Layout | `PascalCase` + `Layout` | `DashboardLayout.tsx` |
| shadcn primitive | `kebab-case.tsx` | `button.tsx` |
| Hook | `useX.ts` | `useDebounce.ts` |
| Feature files | fixed names | `api.ts`, `keys.ts`, `hooks.ts`, `index.ts` |
| Guard | `requireX.ts` | `requireAuth.ts` |
| Store | `xStore.ts` | `authStore.ts` |
| Worker | `camelCase.worker.ts` | `waveform.worker.ts` |
| Types | `camelCase.types.ts` | `stations.types.ts` |
| Test | source + `.test` | `StationCard.test.tsx` |
| CSS, assets, folders | `kebab-case` | `station-marker.svg`, `seismic-events/` |
| Constants (in file) | `UPPER_SNAKE_CASE` | `MAX_ZOOM` |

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
npm i react-router @tanstack/react-query zustand zod \
  tailwindcss @tailwindcss/vite \
  clsx tailwind-merge class-variance-authority lucide-react tw-animate-css comlink echarts
npm i -D @types/node eslint-plugin-check-file openapi-typescript \
  vitest @testing-library/react jsdom msw
npx shadcn@latest init
```

Optional: `openapi-fetch` (typed FastAPI client), `@tanstack/react-query-devtools`, `prettier` + `prettier-plugin-tailwindcss`, `husky` + `lint-staged`, `rollup-plugin-visualizer`, `react-i18next`.

## Key configuration

```ts
// vite.config.ts
plugins: [react(), tailwindcss()],
resolve: { alias: { "@": path.resolve(__dirname, "src") } },
server: { proxy: { "/api": "http://localhost:8000" } },
```

```css
/* styles/globals.css */
@import "tailwindcss";
@import "./theme.css";   /* @theme tokens, @font-face */
@import "./base.css";
@custom-variant dark (&:where(.dark, .dark *));
```

```ts
// config/env.ts — the only place that reads import.meta.env
export const env = z.object({
  VITE_API_URL: z.string().default("/api"),
}).parse(import.meta.env);
```

`tsconfig.json`: `"strict": true`, `"noUncheckedIndexedAccess": true`.

Types from FastAPI: `npx openapi-typescript http://localhost:8000/openapi.json -o src/types/api.d.ts`.

## Where things go

- **Backend calls:** `lib/api/backend.ts` → consumed in `features/<name>/api.ts` → wrapped by hooks in `hooks.ts`. Pages never call `fetch`.
- **External public APIs:** one client per service in `lib/api/external/`, built from `createClient()`.
- **APIs needing a key, blocked by CORS or rate-limited:** proxy through FastAPI (`app/services/`). Never put secrets in `VITE_*`.
- **Middleware:** route guards as router loaders (`app/guards/`), fetch interceptors (`lib/api/interceptors.ts`), error boundaries (`ErrorBoundary.tsx` + `errorElement`).
- **Settings:** build-time in `config/env.ts`; per-deployment values in `public/config.json`, loaded and Zod-validated in `main.tsx` before render.
- **Assets:** imported in code → `src/assets/` (or `features/<name>/assets/`); fixed URL → `public/`; large or changing data → FastAPI.
- **Auth:** httpOnly cookies set by FastAPI, not `localStorage`.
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
7. Add a thin `*Page.tsx` in `routes/` that calls the hooks; register it in `app/router.tsx` with `lazy`, inside the right layout, with a guard loader if needed.
8. Add colocated `*.test.tsx` with MSW handlers in `src/mocks/`.
9. Regenerate `api.d.ts` if backend schemas changed.

## Review checklist

- [ ] No `fetch` or `import.meta.env` outside `lib/api` / `config`
- [ ] No deep imports into another feature
- [ ] No API data copied into Zustand
- [ ] No hardcoded hex colors; no long `@apply`
- [ ] Filenames follow the table; ESLint passes
- [ ] Heavy processing in `workers/`, not components
- [ ] CI: `tsc --noEmit` → `eslint` → `vitest run` → `build` → `api.d.ts` up to date