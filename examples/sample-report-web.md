# Example: elevate report (web, abbreviated)

This example shows two dimensions and the First move section in full to demonstrate shape, tone, and grounding for a web app. A real report contains all seven dimensions with 5 items each (35 total).

The "project" here is a fictional B2B customer-analytics dashboard called **Cohort** — Next.js 14 App Router, React Server Components, Postgres via Prisma, Stripe for billing, deployed on Vercel.

The dimensions covered here (Reliability, Security) are different from the iOS example so a reader sees the platform-specific lenses in action.

---

# Elevate Plan: Cohort

> Platform: web (inferred — `package.json` lists `next@14.2`, `react@18.3`, `@prisma/client`; `next.config.mjs` present)
> Surveyed: 2026-05-06
> Coverage: full — `app/`, `lib/`, server actions, middleware, env config, dependency manifests
> Attractiveness anchor: Linear (user-supplied)

## Reliability

### 1. Add timeout and retry to the analytics API client
- **Location:** `lib/api/client.ts:34`
- **Do:** `fetch` calls have no `AbortController`, no timeout, and no retry. Wrap in a `withRetry(fn, { attempts: 3, backoff: 'exponential' })` helper and add a 10-second `AbortSignal.timeout(10_000)`. Retry on 502/503/504 and network errors only — not on 4xx.
- **Why:** Vercel logs show ~2% of analytics requests time out at 30 s waiting for a response that already failed upstream. Users see a hung loading state instead of a recoverable error.
- **Effort:** S · **Impact:** M

### 2. Make Stripe webhook ingestion idempotent
- **Location:** `app/api/webhooks/stripe/route.ts:18`
- **Do:** The webhook handler doesn't check `event.id` against a dedupe table before processing. Add a `webhook_events` table with a unique constraint on `(provider, event_id)` and short-circuit duplicates with `200 OK` before any side effects.
- **Why:** Stripe retries webhooks for up to 3 days. Without idempotency a delayed retry can double-credit a customer or re-fire downstream emails — both real incidents this quarter.
- **Effort:** S · **Impact:** L

### 3. Cache the customer-segments query with explicit invalidation
- **Location:** `app/(dashboard)/segments/page.tsx:12`
- **Do:** The segments query runs on every page load (~800 ms p50). Wrap with `unstable_cache` keyed by `(orgId, filterHash)` with a 5-minute TTL, and invalidate via `revalidateTag('segments')` from the four mutation paths in `app/actions/segments.ts`.
- **Why:** Cold visits feel slow and the upstream Postgres query runs harder than needed. Cache invalidation is well-defined here (only four mutation paths), so this won't drift.
- **Effort:** M · **Impact:** M

### 4. Handle partial failure on bulk CSV import
- **Location:** `app/actions/import.ts:47`
- **Do:** The CSV import is all-or-nothing — a bad date on row 3,000 of 5,000 rolls back the whole import without telling the user which row. Switch to row-level transactions, return a per-row result map, and surface a "1,234 imported, 12 skipped" summary plus a downloadable error CSV.
- **Why:** Users with messy spreadsheets currently can't import anything until every row is perfect. This is the #1 support ticket and the Reliability gap that costs the most onboarding revenue.
- **Effort:** M · **Impact:** L

### 5. Version the React Query cache key namespace
- **Location:** `lib/query/keys.ts`
- **Do:** Cache keys are unversioned, so a deploy with a changed response shape can serve stale data from `localStorage` and crash on render. Prefix every key with `__v1_` (a single constant) and bump on shape changes.
- **Why:** Two production bugs in the last quarter traced to this. A versioned key is a one-line change that closes the entire class.
- **Effort:** S · **Impact:** M

## Security

### 1. Move the Postgres connection string out of `NEXT_PUBLIC_*`
- **Location:** `.env.local` and `lib/db.ts:7`
- **Do:** `NEXT_PUBLIC_DATABASE_URL` is referenced in `lib/db.ts` and bundled into the client JS. Rename to `DATABASE_URL`, ensure the import path runs server-side only, and verify with `next build && grep DATABASE_URL .next/static` that the credential is gone from the bundle.
- **Why:** This is a credential leak. The DB is currently behind IP allowlisting that masks the impact, but security depth-in-defense should never depend on a single layer that wasn't designed as the last line.
- **Effort:** S · **Impact:** L

### 2. Adopt a strict Content Security Policy
- **Location:** `next.config.mjs` and a new `middleware.ts`
- **Do:** No CSP today. Start with a report-only policy (`default-src 'self'; script-src 'self' 'nonce-...' https://js.stripe.com; report-uri /api/csp`) and enforce after two weeks of clean reports.
- **Why:** Mitigates an entire class of XSS that the team has been lucky to avoid. Free win for a SaaS app handling customer data.
- **Effort:** M · **Impact:** M

### 3. Move auth tokens from `localStorage` to HttpOnly cookies
- **Location:** `lib/auth/storage.ts` and `app/actions/auth.ts`
- **Do:** JWTs are stored in `localStorage` and read on every request. Switch to HttpOnly, Secure, SameSite=Lax cookies set by the server-side login action; rework the API client to omit the bearer header and rely on cookies.
- **Why:** `localStorage` is reachable from any script that runs in the page; an XSS in any third-party widget steals every session. Cookies move the secret out of JS reach.
- **Effort:** M · **Impact:** L

### 4. Triage `pnpm audit` and gate it in CI
- **Location:** `package.json`, `pnpm-lock.yaml`, `.github/workflows/ci.yml`
- **Do:** `pnpm audit` reports 18 advisories, 3 high. Drop unused packages where possible, pin or override unavoidable transitive deps, and add `pnpm audit --prod --audit-level=high` as a CI gate so new highs require a conscious choice.
- **Why:** Two of the three highs are in active dependency trees. The CI gate prevents new ones from sliding in unnoticed during the next dependency bump.
- **Effort:** S · **Impact:** M

### 5. Lock down the `/admin` route group at the edge
- **Location:** `middleware.ts`
- **Do:** `/admin` is protected by an in-page check that runs after the bundle ships, so the JS for the admin UI is downloadable by any logged-in user. Add an edge middleware check on the `/admin` matcher that returns 404 before the bundle is served.
- **Why:** Reduces leaked surface area. Today, code-splitting hides the worst of it, but the admin chunks remain discoverable via a network-tab pull — and they reveal feature names the team hasn't announced.
- **Effort:** S · **Impact:** M

## (Performance, Functionality, Stability, Usability, Attractiveness/Sexiness — each 5 items in a real report.)

---

## First move

**Move the Postgres connection string out of `NEXT_PUBLIC_*`** (Security)

Of the items here, this is the only one that is a credential leak in production. The IP allowlist masks the impact today, but security depth-in-defense should never depend on a single layer that wasn't designed as the last line — if the allowlist is widened (for a contractor, a partner, a CI runner) the leak becomes immediately exploitable. The fix is one rename, one import-path adjustment, and a bundle-grep verification. Under a day's work, removes a class of "we got lucky" from the threat model, and the team can ship it on the next deploy without coordinating with anyone outside engineering.

## Deferred

- "Add an open-source observability pipeline" — observability is a real gap, but didn't land in any one dimension's top 5; opening as a separate spike rather than padding here.
- "Migrate Pages Router fragments to App Router" — partially complete; the audit reflects current state, not in-flight work.
- "Add SOC 2 Type 1 evidence collection" — process work, not codebase work; out of scope for an elevate audit.
