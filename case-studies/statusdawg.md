# StatusDawg — engineering case study

## What it is

StatusDawg is a free status-page service. Register endpoints, and it checks them on a schedule, opens and resolves incidents on its own, publishes a public page at `/status/<slug>` with 30-day uptime, and emails subscribers when things break or recover. The twist: incident summaries are written by an LLM, behind a guard that refuses to let it invent facts.

## Links and stack

- Live: <https://statusdawg.vercel.app>
- Repo: <https://github.com/webdevshayan/statusdawg>
- Stack: Next.js 15 (App Router), TypeScript strict, Tailwind, Drizzle ORM + Turso, Vercel Cron, hand-rolled scrypt credential auth, LLM over OpenAI-compatible APIs (OpenRouter default), optional Resend.

## Architecture highlights

- **SSRF defense that assumes hostile input.** Check URLs are user-supplied and the checker runs on Vercel, where a careless fetch is a pivot into cloud metadata. Validation runs at write time and again at every redirect hop, with DNS re-resolved each time — and the transport connects to the *validated IP only*, closing the rebinding window (`src/lib/ssrf/`, ADR-001). A redirect landing on a private range aborts the check, recorded as a failure with `status_code: null` so incident counting stays honest. Intranet monitoring is deliberately unsupported.
- **Incident state machine with hysteresis on both edges.** 3 consecutive failures open an incident, 3 consecutive successes resolve it; anything shorter is a flap — no state change. A partial unique index guarantees one open incident per component (ADR-002).
- **LLM summaries that cannot invent numbers.** The model sees structured JSON only — timestamps, status codes, latencies, names; never page HTML. A post-guard extracts every integer and timestamp from the output and requires each to exist in the input; violation means one retry, then a deterministic template (ADR-003). Demonstrated for real: a mock summary claiming *"Root cause: DDoS attack of 9999 requests per second for 42 minutes"* was rejected — 9999 and 42 appear nowhere in the input — and replaced with the template.
- **A drift-free migration gate.** Every schema change ships reversible migrations, and CI reproduces `up → down → up` comparing schema fingerprints.

## The QA round

The verification round earned its keep:

- **The production database had never been migrated — and health didn't notice**, because the `/api/health` ping is a bare `SELECT 1`, which succeeds on any schema. A green check was masking a broken deployment; migrations are now a required deploy-pipeline step.
- **Client forms crashed on error bodies.** Calling `res.json()` unconditionally on a failed response throws an uncaught `SyntaxError` on empty or HTML bodies — the user saw nothing. A shared safe-parse helper now degrades to plain text, then generic copy, with regression tests per shape.
- **The dashboard queried every component in the database** and filtered ownership in JavaScript; it now scopes via an ownership join.
- **The public status snapshot ran ~3N+2 queries per render**; it is now ≤3 statements regardless of component count.

Net effect: **+33 regression tests** (227 → 260 total).

## Numbers

- 259 passing Vitest tests (one env-gated real-LLM test skips without a key)
- `tsc --noEmit` strict with `noUncheckedIndexedAccess`: 0 errors
- `eslint .`: 0 problems, 0 warnings
- Migration gate: schema fingerprint identical after `up → down → up`

## Known limitations (honest)

- **Vercel Hobby cron has a daily floor.** The shipped `vercel.json` schedule fires once a day — not a real pulse. The documented fix (ADR-005) is a GitHub Actions `* * * * *` heartbeat hitting the same bearer-authed endpoint, zero code change; public copy never claims "checked every minute".
- **No Resend key, no delivery.** Subscriber alerts are stored as `pending` — visible, not silently dropped (ADR-004). Configuring the key later can re-drive open-incident alerts; resolve events are never re-sent.
- **Rate limiting is in-memory and per-instance** — a best-effort serverless ceiling, not a hard global guarantee.
- **No body parsing in v0.1:** a page that returns 200 while displaying "everything is broken" reads as up.
