# happy-adoptions-ai

Part of the **Happy Factory** suite (~23 sibling Next.js apps under `/Users/fernando/Documents/git-projects/ai/`) sharing brand, auth, and AI integration patterns.

## Project Overview

Happy Adoptions AI is a multi-role dog adoption PWA. Adopters complete a lifestyle quiz and get AI-ranked matches against dog listings (Cohere); shelter volunteers post dogs, get AI-generated "ideal adopter" assessments, and can run photo-based visual similarity search (Groq Llama Vision) to find look-alike dogs. It also includes an Anthropic-powered chat advisor for adoption questions. The app is bilingual (English / Castilian Spanish `es-ES`) via `next-intl`, targeting the Iberian Peninsula as its primary region. Deployment target is Cloudflare Workers (via `@ducanh2912/next-pwa` + OpenNext), though the current deploy tooling is incomplete (see Gotchas).

## Quick Start / Commands

From `package.json` — this is the full script set, there is no test script:

```bash
npm run dev     # next dev --webpack
npm run build   # next build --webpack
npm run start   # next start
npm run lint    # next lint
```

No test framework is configured (no `test` script, no `*.test.js` files found).

## Architecture

- **Framework:** Next.js 16 (App Router), React 19, JavaScript (`.jsx`/`.js`, not TypeScript). Path alias `@/*` → `src/*` (`jsconfig.json`).
- **Routing:** `src/app/(app)/` route group holds the authenticated shell (dashboard, quiz, results, dogs/[id], assess, post-a-dog, shelters) sharing `(app)/layout.jsx`. `src/app/login`, `src/app/chat`, `src/app/offline` sit outside that group.
- **API routes:** `src/app/api/**/route.js` — auth (magic link + test login), assess, chat (streaming), dog-posts, favorites, match, photo-describe/photo-search (vision), profile, shelters.
- **State/context:** `src/context/` — `AppContext`, `AuthContext`, `RoleContext` (adopter vs. volunteer role, persisted to `localStorage` under `adoption_role`), `LocaleContext`, `ThemeContext`. All are client-side React context providers wired up in `src/components/Providers.jsx`.
- **Database:** Neon serverless Postgres via `@neondatabase/serverless`. Single accessor `sql` in `src/lib/db.js` (tagged-template query fn, lazily instantiates from `DATABASE_URL`). Schema lives in `src/db/migrations/*.sql`, applied manually (`psql $DATABASE_URL -f src/db/migrations/001_init.sql`) — no migration runner/tool wired in. Tables: `users`, `magic_links`, `adopter_profiles`, `dog_posts`, `linked_shelters`, `shelter_dogs_cache` (cross-app data synced from `shelter-ai`), `match_sessions`, `favorites`.
- **AI integrations:**
  - `src/lib/ai/match.js` — Cohere (`command-a-03-2025`) for adopter↔dog matching, dog assessment ("ideal adopter" profile), and volunteer-role matching. Prompts return structured JSON parsed with a regex `{...}` extraction + try/catch fallback pattern (repeated across all three functions).
  - `src/lib/ai/vision.js` — Groq (`meta-llama/llama-4-scout-17b-16e-instruct`) describes dog photos into structured JSON traits (server-compressed via `sharp` to ≤200KB JPEG first); Cohere then ranks candidate dogs by visual similarity against a search photo.
  - `src/app/api/chat/route.js` — Anthropic SDK (`claude-haiku-4-5-20251001`), streamed via `ReadableStream`, injects the signed-in adopter's profile + shortlist (favorites) into the system prompt if authenticated; falls back to guest chat otherwise. Errors are smuggled into the stream as a `\x00ERROR:` sentinel — the client must know to look for this prefix.
- **i18n:** `next-intl`. `src/i18n/config.js` defines `locales = ['en', 'es-ES']`, default `en`. No URL-based locale routing — locale is a client preference (`localStorage`) with `Accept-Language` fallback, not a path prefix. AI prompts and magic-link emails accept a `locale`/`language` param and append a locale instruction rather than using separate templates. See `docs/specs-happy-adoptions-ai/SPEC.md` for the full i18n spec (phased roadmap, translation namespaces, terminology glossary).
- **PWA:** `next-pwa` (`next.config.js`) — disabled in dev, `NetworkOnly` for `/api/*` and `/login`, `CacheFirst`/`StaleWhileRevalidate` for static assets/fonts, offline fallback at `/offline`.

## Auth Pattern

- **Session:** `iron-session`, cookie name `adoptions_session`, 30-day maxAge, `httpOnly`/`sameSite=lax`/`secure` in prod. Two helpers in `src/lib/auth/session.js`:
  - `getSession()` — for handlers using `next/headers` `cookies()`.
  - `getSessionForResponse(request, response)` — required when the handler builds its own `NextResponse` (session mutations via `cookies()` won't attach `Set-Cookie` to a manually-constructed response).
  - `requireAuth()` — returns `{ session, error }`, `error` is a ready-to-return 401 `Response`.
- **Primary login:** passwordless magic link (`src/lib/auth/magic-link.js`) — token hashed with SHA-256, 60-min expiry, 5/hour rate limit per email, emailed via Resend (falls back to console-logging the link in dev if `RESEND_API_KEY` is unset). Emails are localized (`en`/`es-ES`) via an inline `EMAIL_STRINGS` map.
- **Test login:** `POST /api/auth/test-login` (`src/app/api/auth/test-login/route.js`) — matches the cross-app Happy Factory standard. Accepts two configurable credential pairs via env (`TEST_LOGIN_EMAIL[_2]` / `TEST_LOGIN_PASSWORD[_2]`); gated client-side by `NEXT_PUBLIC_ENABLE_TEST_LOGIN` (checked in `src/app/login/page.jsx`). Route itself just 401s if creds aren't configured/don't match — there's no explicit prod/env guard in the route, so keep the env vars unset in production.
- **Route protection:** `src/middleware.js` — allowlists `/login`, `/api/auth/*`, `/api/photo-describe`, `/api/photo-search`, static assets; everything else requires the `adoptions_session` cookie or redirects to `/login`.

## Environment Variables

From `.env.example` (canonical) and `.dev.vars.example` (Cloudflare Workers dev secrets subset):

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_APP_URL` | Base app URL (used in magic link origin) |
| `DATABASE_URL` | Neon Postgres connection string |
| `SESSION_SECRET` | iron-session password, ≥32 chars |
| `TEST_LOGIN_EMAIL` / `TEST_LOGIN_PASSWORD` | Test login credential pair 1 |
| `TEST_LOGIN_EMAIL_2` / `TEST_LOGIN_PASSWORD_2` | Test login credential pair 2 |
| `NEXT_PUBLIC_ENABLE_TEST_LOGIN` | Client-side flag to show test login UI |
| `RESEND_API_KEY` / `EMAIL_FROM` | Magic-link email delivery (Resend) |
| `ANTHROPIC_API_KEY` | Chat advisor (`/api/chat`) |
| `COHERE_API_KEY` | Matching + assessment + visual-similarity ranking |
| `GROQ_API_KEY` | Photo vision description |
| `SHELTER_API_URL` / `SHELTER_API_SECRET` | Optional cross-app integration with `shelter-ai` |

Note: `.github/workflows/*.yml` reference `NEXT_PUBLIC_SUPABASE_URL`/`NEXT_PUBLIC_SUPABASE_ANON_KEY` — these are stale/unused (the app runs on Neon, not Supabase); see Gotchas.

## Code Conventions

- Plain JavaScript + JSX, no TypeScript.
- Styling: Tailwind CSS v4 (`@tailwindcss/postcss`) plus a large set of hand-rolled utility/component classes in `src/app/globals.css` (`.card`, `.btn`/`.btn-primary`/`.btn-leaf`/`.btn-sun`/`.btn-ghost`/`.btn-danger`, `.input`, `.badge-*`, `.dog-card`, `.modal`, `.bottom-nav`, `.grid2`/`.grid3`, `.checkbox-card`, quiz step styles). Design tokens (`--color-bark`, `--color-leaf`, `--color-sun`, `--color-clay`, etc., fonts `Fraunces`/`DM Sans`) are defined in `@theme` and mirrored as `:root` CSS vars with a `.dark` override block.
- **Grid gotcha:** the platform convention elsewhere is to use a `.card-grid` class instead of inline `gridTemplateColumns` (inline grids break mobile). This app does **not** consistently follow that — `assess/page.jsx`, `dashboard/page.jsx`, `results/page.jsx`, and `post-a-dog/page.jsx` all use inline `style={{ gridTemplateColumns: ... }}`, mixed with a `grid2-mobile` class hook that collapses to 1 column under a mobile breakpoint in `globals.css`. Treat existing inline grids here as legacy — prefer the `.grid2`/`.grid3` classes (or the platform's `.card-grid` convention) for new grid layouts rather than copying the existing inline pattern.
- Import alias: use `@/...` (maps to `src/`), not relative `../../` chains.
- Server-only singletons (DB client, Cohere/Groq/Anthropic clients) are lazily constructed module-level (`let _client; function getClient() {...}`) — follow this pattern for any new external client rather than instantiating per-request.
- AI JSON responses are parsed defensively everywhere: regex-extract the first `{...}` block, `JSON.parse`, catch and return a typed empty/fallback shape. Follow this pattern for new AI calls rather than trusting raw model output.

## Gotchas

- **No test suite.** `lint` is the only quality gate wired into `package.json`.
- **No migration tooling.** SQL migrations in `src/db/migrations/` are applied by hand with `psql`; there's no migration runner tracking what's been applied.
- **Deploy scripts referenced but missing.** `.github/workflows/deploy-cloudflare*.yml` call `npm run deploy:dev` / `npm run deploy:cf`, but no such scripts exist in `package.json`, and there's no `wrangler.toml`/`wrangler.jsonc` in the repo despite `.wrangler/` and `.open-next/` build output directories being present. Deployment automation here is stale/incomplete — verify before relying on CI.
- **CI env vars reference Supabase**, not the Neon `DATABASE_URL` the app actually uses — likely copy-pasted from a different sibling app's workflow template.
- **`localStorage` keys used directly by contexts:** `adoption_role` (`RoleContext`) and `adoptions_locale` (locale preference per the spec doc) — keep these in sync if refactoring.
- Chat streaming errors are sent in-band as a `\x00ERROR:<message>` prefix in the plain-text stream body, not as an HTTP error status — any client consuming `/api/chat` must parse for this sentinel.
