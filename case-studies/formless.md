# Formless — engineering case study

## What it is

Formless turns any static page into a contact form: paste one `<script>` tag and it injects the form, handles CSRF and validation, and delivers submissions to your Telegram (email optional) behind a spam filter.

## Links and stack

- Live: <https://formless-xi.vercel.app>
- Repo: <https://github.com/webdevshayan/formless>
- Stack: Next.js 15 (App Router), TypeScript strict, Tailwind, Drizzle ORM + Turso, Telegram Bot API + Resend email stub, static CSP-safe embed script, Vercel.

## Architecture highlights

- **Rate limiting that cannot be raced.** The limiter records the hit FIRST — a single conditional `INSERT ... SELECT ... WHERE count < 10` into a `rate_limit_hits` table; quota reserves with one conditional `UPDATE ... WHERE used < 50` (contracts/data.md §5.5). Proof: the old read-count-then-write code accepted **15 of 15** parallel submits in production (35+ submits, zero 429s). The atomic rewrite yields exactly **10 × 202 + 5 × 429**; a burst at 45/50 quota admits exactly 5, the counter landing on 50 — never 51.
- **CSRF designed for third-party embeds.** A double-submit cookie fails when the browser blocks third-party cookies, so the token itself is signed — HMAC-SHA256 over `{form-id}.{issued_at}`, ≤1h TTL, form-bound — and authoritative; the cookie match stays as the second factor for the same-origin iframe fallback (api.md §5.2). CORS origin-echo + credentials exist on exactly the two `/f/` JSON routes only.
- **Spam defense that records instead of dropping.** Honeypot → heuristics (URLs, gibberish, velocity) → key-gated LLM scoring. Every submission is stored with its score and flags; a score ≥70 suppresses the notification, never the record. A form is a lead funnel — silently dropping input turns spam defense into data loss (ADR-002).
- **Notifications with honest degradation.** One provider interface; `Promise.allSettled` fan-out; every outcome writes a delivery row; dispatch runs after the 202 via `after()`, outside the request path. No tokens configured (the shipped default): providers report 'skipped' and the dashboard shows "delivery pending", never an error; adding a token later is env + redeploy, zero code changes (ADR-001).

## The QA round

- **The embed stylesheet wiped itself on mount.** `mount()` ran `root.innerHTML = ''` after appending the injected stylesheet — every embed rendered unstyled and the honeypot was visible to humans. The fix re-appends the stylesheet after every root wipe; the regression test fails against the old embed.js (verified pre-fix).
- **The rate limiter never fired in production** — read-count-then-write lost every race: parallel requests all read the same stale count. Fixed atomically (above), pinned by concurrency tests that fail against the old code.
- **Security headers were missing.** `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy` now set on all routes; the iframe-fallback pages stay framable but still get nosniff + referrer. Pinned by tests, verified live.
- **46 type errors across test files were invisible to CI** — a widened `paramsOf()` generic, plus no typecheck gate. `tsc --noEmit` is now a required script: 0 errors.

Net effect: **+10 regression tests** (105 → 115 total), including the concurrency pair that fails against the old limiter.

## Numbers

- 115 passing Vitest tests across 13 files
- `tsc --noEmit`: 0 errors; `eslint`: 0 problems; build green
- `embed.js`: 2,686 bytes gzipped (~2.7KB) — well under the 15KB test-enforced budget
- Live probe: `/health` → `{"status":"ok","db":"up"}`; security headers present; a full CSRF + submit round-trip measured 1.3–1.7s (3 samples)
- Migrations: `up → down → up` green on a scratch DB

## Known limitations (honest)

- **Delivery needs your tokens.** Without `TELEGRAM_BOT_TOKEN` / `RESEND_API_KEY` — the shipped default (ADR-001) — submissions show as "delivery pending": stored, visible, not sent. The Resend path is additionally stub-only until a key exists (N-T8).
- **Submit latency is dominated by geography.** The prod Turso DB (ap-south-1) sits far from the Vercel functions (iad1): ~400ms cross-region per query; submits measured 1.3–1.7s live. Documented fix — DB co-location, ~3–4× faster, zero code change — deliberately deferred.
- **Form creation is API-first.** No dashboard create-form UI yet — the empty state points you at `POST /api/forms`.
- **The dashboard's foreign-form page returns 200 with an empty state, not a 404** (cosmetic; the API 404s with no existence leak).
