# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev     # start dev server (localhost:3000)
npm run build   # production build
npm run start   # run a production build
npm run lint    # next lint (eslint-config-next, core-web-vitals)
```

There is no test suite/runner configured in this repo (no Jest/Vitest/Playwright config, no `*.test.*`/`*.spec.*` files).

## Architecture

This is a Next.js 14 App Router admin panel (plain JS fetch + React Query/Axios, no server actions, no API routes of its own — it's purely a client for a separate backend API).

### Page → Component split

Every route under `app/` (e.g. `app/dashboard/page.tsx`, `app/manage-users/page.tsx`) is a thin wrapper that renders a single matching `"use client"` component from `app/components/<name>-component/`. That component — not the page file — owns everything: layout, data fetching, and local modal state. There is no shared authenticated layout; each top-level component manually renders `<SideNav />` and `<TopNav />` itself (see `DashboardComponent.tsx`, `ManageUsersComponents.tsx`). When adding a new authenticated page, follow this same split rather than putting logic in `page.tsx`.

Dynamic routes follow the same pattern nested under `[id]`: `app/manage-users/[id]/{page,contract,monitor-source,orgz-plan}`, `app/subscription/[id]`, `app/contract-plan/[id]`.

Some older sections of the app (`app/income`, `app/contract-plan`, `app/manage-users/[id]/*`, `app/sub-plans`) put the fetch logic directly in the route's `page.jsx` instead of a separate component — both patterns exist side by side.

### Auth

Auth is a single cookie named `token` (set via `js-cookie` in `LoginComponent` after `POST /sign-in/admin`), plus `email` in `localStorage` for display purposes. `middleware.ts` gates nearly every route (matcher excludes only `api`, `_next/static`, `_next/image`, `icon.png`, `logo.svg`): if the `token` cookie is present and the path is one of `/`, `/login`, `/api/public`, it redirects to `/dashboard`; if the cookie is absent and the path isn't one of those, it redirects to `/`. There's no token refresh or expiry handling — a 401 from the API is the only other place a client gets logged out (see below).

### Two coexisting data-fetching patterns — be aware of both

1. **React Query + shared axios instance** (`app/utils/Axios-interceptors.ts`, exported as `api`). Its request interceptor attaches `Authorization: Bearer <token>` automatically — reading the cookie via `next/headers` on the server or `js-cookie` on the client — and its response interceptor hard-redirects to `/` on any 401.
2. **Raw `fetch()` calls** scattered across page/component files, each manually re-reading `Cookies.get('token')` and building the `Authorization` header by hand, with no shared 401 handling.

Both patterns are frequently used in the *same* component (e.g. `ManageUsersComponents.tsx` uses `api.get` for the initial list but a raw `fetch` for the filtered query). Both now read the backend host from the single `NEXT_PUBLIC_BASE_URL` env var (`.env`) instead of each hardcoding its own URL — keep it that way; don't reintroduce a literal `https://...` host in either pattern.

### Styling

Tailwind, with custom color tokens (`primary-color`, `secondary-color`, `text-color`) defined as CSS vars in `app/globals.css` and mapped in `tailwind.config.js` — the only Tailwind config file in the repo (there used to be a second, unused `tailwind.config.ts` that silently shadowed nothing since `.js` wins Tailwind's resolution order; it was removed — don't re-add a `.ts` config alongside the `.js` one).

### Known stray route

`app/components/manage-users-component/[id]/page.jsx` is a placeholder `page.jsx` left inside the `components` tree. Because Next's App Router treats *any* `page.*` under `app/` as a route regardless of folder name, this exposes a dead `/components/manage-users-component/[id]` route rendering literal text `page`. Keep this in mind before adding new files under `app/components/**` — a stray `page.tsx`/`page.jsx` there will be routed.
