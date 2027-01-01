# InboxZeroer — engineering case study

## What it is

InboxZeroer is a self-hosted, single-user email triage agent. It connects to your IMAP account, syncs unread mail as *metadata only*, classifies it against a label vocabulary you define using an LLM, drafts short replies for your approval, and publishes a daily digest. It never sends anything: approving a draft puts text on screen for you to copy out.

## Links and stack

- Live: <https://inboxzeroer.vercel.app>
- Repo: <https://github.com/webdevshayan/inboxzeroer>
- Stack: Next.js 15 (App Router), TypeScript strict, Tailwind, Drizzle ORM + Turso (libsql), imapflow, OpenAI-compatible LLM (OpenAI or OpenRouter, resolved at boot), Node 24, Vercel.

## Architecture highlights

- **A privacy seam enforced by tests, not comments** (`contracts/llm.md`). The only data that may leave the box to the LLM is `{sender, subject, snippet}`, HTML-stripped and hard-truncated to 280 characters. The full body exists in memory only long enough to cut that snippet; the schema has *no body column at all*. Transport-intercept tests assert the exact payload keys (a `.strict()` zod schema rejects anything extra, so fields cannot leak by accident), and a DB-dump scan after a sync that planted a marker past character 280 finds zero matches.
- **Never auto-send.** Drafts are created `pending` and only transition to approved/rejected by a human; a `nosend` gate test asserts no SMTP or outbound-email symbol exists anywhere in `src/`.
- **Credentials at rest are worthless in a stolen dump.** IMAP app passwords are AES-256-GCM envelopes (`v1:iv:ciphertext:tag`) with AAD binding to the account row: a ciphertext transplanted onto another account fails decryption, a wrong key throws instead of returning bytes (ADR-002).
- **Check-first account connection.** A live IMAP connect runs before save; on failure the API returns 502 `IMAP_UNREACHABLE` and nothing is persisted.

## The QA round

- **Tailwind was silently not compiling.** The repo had no PostCSS config, so the build emitted 21,298 bytes of raw, uncompiled Tailwind source with zero utility rules. Nothing errored — the UI was simply unstyled. The fix ships a regression test compiling `globals.css` through the plugin and asserting utility rules exist (compiled output: 12,140 bytes, 70 utility selectors).
- **An invalid `ENCRYPTION_KEY` format 500'd every DB-backed route.** The key must decode to exactly 32 bytes (ADR-002); boot validation now fails fast naming the offender. Fixed on the deploy side, where it belonged.
- **Failures were invisible.** A 500 rendered as an empty state and the digest view hung on "Loading digest…" forever. A shared `fetchJson` with a 15-second deadline plus a retry-able error banner moved every list to an explicit loading/ready/error state.

Net effect: **+28 regression tests** (127 → 155 total).

## Numbers

- 154 passing tests across 26 files (the 1 skip is the env-gated real-LLM evidence test — one real classification ran for evidence: `label=finance, confidence=0.99` on a fixture invoice email)
- `tsc` strict: 0 errors; `eslint`: 0 problems
- Migrations `up → down → up`: schema identical (down leaves zero user tables)
- Security batteries: wrong-key and ciphertext-transplant rejections, byte-identical 401s for unknown-user vs wrong-password, IDOR 404s across email/draft/rule routes

## Known limitations (honest)

- **No real IMAP server was available in the build sandbox.** The check-first error path (502 `IMAP_UNREACHABLE`) is verified live and sync tests run against a fixture server; a real-provider sync has not been exercised end-to-end yet.
- **The daily digest needs your own Telegram bot token**; without one it degrades to the dashboard plus a one-line log (ADR-003). Vercel Hobby cron runs it at most once per day.
- **Rate limiters are in-memory and per-instance** — best-effort ceilings on serverless, not hard global guarantees.
- **Snippet-only triage cuts both ways:** the LLM never sees the body, so classification runs on sender, subject, and the first 280 characters — the privacy feature doing its job, and a ceiling on quality.
