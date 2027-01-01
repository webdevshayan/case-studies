# ScreenTraveler — case study

**Problem.** People want to know when a page changes: a restock, a price drop,
a status flip. Existing watchers are either toys (plain HTTP polling, no
rendering, no sessions) or enterprise monitoring priced for teams. ScreenTraveler
is a consumer product: point it at a URL + a CSS selector with a condition
(`price-below:49.99`), set a cadence, and get notified when the condition is
met — with a real browser where pages need one.

**Constraints.** Solo-built on Vercel's Hobby plan: daily-only native crons,
60-second function caps, 250 MB bundles, one shared Turso database. Optional
notification credentials (Telegram, Resend) could not be assumed. And the
product's hardest rule was ethical: captchas are *reported*, never bypassed.

**Architecture.** See ARCHITECTURE.md in the repo — the short version: a
service layer that owns authorization (every query joins on the session user —
the IDOR wall), and a storage-agnostic check engine (`runWatch(EngineDb, …)`)
behind two page fetchers: fetch+cheerio by default, real Chromium
(`@sparticuz/chromium`) for `render: true` watches, with screenshots stored as
capped JPEG data URIs in Turso.

**The hard part.** Scheduled checking that survives serverless. The first
working version lost data in exactly the way serverless loves to lose it: the
replay ledger and rate-limit counters lived in module memory, and Vercel
scatters requests across instances. Live testing caught both (a replayed
Turnstile-style token was accepted on the second instance; six rapid signups
never tripped a 5/min limit because the egress split across instances). The fix
moved both to Turso:

```ts
const inserted = await db
  .insert(schema.usedTokens)
  .values({ tokenHash: key, createdAt: Date.now() })
  .onConflictDoNothing()
  .returning({ tokenHash: schema.usedTokens.tokenHash });
if (inserted.length === 0) return { ok: false, reason: "token replay" };
```

A second latent bug was caught by its own test suite: the SSRF blocklist's IPv6
"multicast" check used the wrong mask and blocked all of `2000::/3` — the
entire public IPv6 internet.

**Numbers.** 42 tests (unit + integration against real Turso), stable green
across three consecutive runs. Live-verified end-to-end: signup → watch →
manual run → `condition_met` → in-app notification; SSRF rejection of 15
malicious URLs; IDOR isolation at the service layer. Hobby cron limitation
worked around with a 5-minute GitHub Actions scheduler calling the
`CRON_SECRET`-guarded endpoint. Two earlier sessions' lessons (file-tracing for
lazy Chromium imports, fail-soft engines) were applied deliberately.

**What I'd do differently.** Pixel diffing (the screenshot bytes are already
captured), a managed queue instead of cron-polling for cadence fidelity, and
email delivery from day one — the in-app verification link works but is a demo
crutch.

**Demo + repo.** https://screentraveler.vercel.app · https://github.com/webdevshayan/screentraveler
