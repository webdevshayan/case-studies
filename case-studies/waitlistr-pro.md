# WaitListr Pro — case study

**Problem.** Launch waitlists get farmed: fake emails inflate leaderboards,
referral chains amplify junk, and CAPTCHA-only defenses decay. WaitListr Pro
ships waitlists where **email verification before counting** is the spine,
referral codes are crypto-random, leaderboards are public but PII-free, and
signups pass Cloudflare Turnstile server verification.

**Constraints.** The solo Vercel + Turso stack; no Cloudflare account (so no
real Turnstile site/secret at build time); no Resend key (so no email sending);
and a rate limit (5/min/IP) that has to mean something on a platform that
scatters requests across instances.

**Architecture.** `handleSignup` (pure, testable) handles dedupe by
(waitlist, email), referral-chain resolution, and verification-state; the
leaderboard counts only rows with `verified_at` set, and a referral only
carries weight when the *referrer* is verified too — killing amplification by
pending junk. The embed loader builds its iframe with DOM APIs and a
validated slug (no string-HTML sinks), and CSV export escapes per RFC 4180.

**The hard part.** Exactly the two defenses that looked done weren't, and only
production could tell. The Turnstile replay ledger and the 5/min/IP limiter
both lived in module memory — invisible locally, broken globally. Live testing
showed a replayed token accepted and six rapid signups sailing through a
5-per-minute limit. The fix moved both into Turso:

```ts
const inserted = await db
  .insert(schema.usedTokens)
  .values({ tokenHash: key, createdAt: Date.now() })
  .onConflictDoNothing()
  .returning({ tokenHash: schema.usedTokens.tokenHash });
if (inserted.length === 0) return { ok: false, reason: "token replay" };
```

plus a fixed-window counter upserted atomically per IP. A subtlety: the
sandbox's egress IP rotates, which masked the limit during testing — the
Turso rows were the only honest evidence (per-IP counts reaching the cap).

**Numbers.** 13 tests: signup/verification flow, referral chains
(verified-only counting), 500-code uniqueness, leaderboard PII check (names
only), Turnstile replay/tamper/real-path mapping, session HMAC, IP hashing.
Live: signup → verify → referral → leaderboard; replayed token → 403;
anonymous CSV export → 401.

**What I'd do differently.** Ship the Turnstile keys first (demo mode is
documented and weaker); add per-IP+per-email dual limiting; move the Turso
region next to the function region to shave the verification round trip.

**Demo + repo.** https://waitlistr-pro.vercel.app · https://github.com/webdevshayan/waitlistr-pro
