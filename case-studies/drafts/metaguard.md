# X thread (5 tweets)

1/ Site owners keep asking "was that an AI bot?" and getting hostile
fingerprinting arms races. MetaGuard is the boring version: one API call →
{verdict, confidence, receipt}. https://github.com/webdevshayan/metaguard

2/ The receipt is the interesting part: a compact JWT-compatible token signed
with a per-site secret. Your middleware verifies it OFFLINE — no round trip,
no trust-my-logs. Tamper one byte and HMAC says no (tested).

3/ Detection heuristics live in exactly one file and are deliberately not in
the public docs. UA patterns, browser-header consistency, behavioral signals
from an optional client snippet, request timing — additive signals, one
verdict.

4/ The boring security: scrypt-hashed API keys (never plaintext), per-key
rate limits, IDOR tests so you only ever see your own sites, and quotas that
actually persist — three of these four were bugs live traffic caught.

5/ Free 10k/day, then $0.001/verification. Node/Next + Laravel middleware
SDKs vendored in-repo. Live: https://metaguard-alpha.vercel.app

# Show HN title
Show HN: MetaGuard – bot verdicts with offline-verifiable receipts

# Show HN body
Most bot-management tools ask you to trust their logs. MetaGuard returns a
verifiable receipt with every verdict: HMAC-SHA256 with a per-site secret you
hold, JWT-compatible format, 90-day expiry — verify offline in your own
process, or online via GET /verify/receipt. Detection runs in one module
(heuristics deliberately undocumented publicly); the API is one POST with an
scrypt-hashed key; the dashboard is multi-user with IDOR-tested isolation.
Honest limits: p95 budget includes a scrypt cost per verify, heuristics are
advisory signals not a security boundary, and billing is v1 (overage is
counted). Repo: https://github.com/webdevshayan/metaguard — live:
https://metaguard-alpha.vercel.app
