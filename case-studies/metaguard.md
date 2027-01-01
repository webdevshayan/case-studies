# MetaGuard — case study

**Problem.** Site owners want to tell AI bots from humans — for analytics
honesty, rate shaping, or content protection — without the hostile
fingerprinting arms race of commercial WAFs. MetaGuard is the reverse business:
one API call (`POST /verify`) returns `{verdict, confidence, receipt}`, and the
receipt is a compact JWT-compatible token the site owner can verify **offline**
with their own per-site signing secret.

**Constraints.** Same solo stack as the rest of the fleet: Next.js on Vercel
Hobby, Turso, no assumption of edge TLS-fingerprint telemetry. The spec's
`p95 ≤ 80 ms` for `/verify` sits against an unavoidable cost: scrypt
verification of the presented API key (~50 ms alone).

**Architecture.** `src/lib/detect.ts` is the only place detection heuristics
live (UA patterns, browser-header consistency, behavioral/interaction signals
from an optional client snippet, request timing) — deliberately not documented
publicly. Sites carry an scrypt-hashed API key plus an encrypted per-site HMAC
secret. Receipts: `header.payload.signature` with `{"alg":"HS256","typ":"MGVR"}`,
90-day expiry, verified by `verifyReceiptOffline()` in the vendored SDK.

**The hard part.** Two bugs that only live traffic could expose. First, the
API contract: the spec pins `POST /verify` at the site root, but the handler
was scaffolded under `/api/verify` — curl got HTML 404 pages, and the fix was a
route move plus a redeploy. Second, a real detection gap: Google signals an
invalid key with **400**, not 401 — a classifier that rotates only on
401/403/5xx would have surfaced the wrong thing; a message-aware rule now
rotates on auth-signalling 400s. And the counter that powers "free 10k/day"
was computed but never persisted — invisible locally, obvious the moment the
dashboard showed zeros.

**Numbers.** 14 tests covering detection heuristics, receipt
sign/verify/tamper/expiry, SDK offline verification, scrypt key hashing, quota
accounting (overage past 10k/day), and IDOR isolation. Live: a `python-requests`
UA scores bot (0.70); a browser UA with behavioral signals scores human (0.99);
a tampered receipt fails verification; per-key rate limiting at 300/min.

**What I'd do differently.** Cache scrypt results per key prefix to open
headroom under the 80 ms budget; add an Ed25519 signing mode so receipts are
verifiable without holding any secret; wire the overage billing.

**Demo + repo.** https://metaguard-alpha.vercel.app · https://github.com/webdevshayan/metaguard
