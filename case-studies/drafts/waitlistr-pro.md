# X thread (5 tweets)

1/ Waitlist leaderboards are trivially farmable: fake emails + referral
chains. WaitListr Pro makes the ranking honest by construction — email
verification before counting, verified-only referral chains.
https://github.com/webdevshayan/waitlistr-pro

2/ Bot resistance without a Cloudflare account? The Turnstile verifier is
fully implemented (server siteverify) and runs in a documented demo mode
otherwise — and the replay ledger is PERSISTENT, because an in-memory cache
died the moment Vercel moved my request to another instance.

3/ Same story for the 5/min/IP rate limit: six rapid signups sailed through
until the counter moved into Turso. The Turso rows were the only honest
evidence — my test IP rotated between requests.

4/ Privacy by construction: the public leaderboard shows names only, raw IPs
are never stored (HMAC'd), referral codes are crypto-random 8 chars from a
lookalike-free alphabet, and the embed widget builds its iframe with DOM APIs.

5/ Live: https://waitlistr-pro.vercel.app — create a list, share the referral
link, watch the verified-only leaderboard. Repo:
https://github.com/webdevshayan/waitlistr-pro

# Show HN title
Show HN: WaitListr Pro – referral waitlists where only verified signups count

# Show HN body
Referral leaderboards are the growth surface, which makes them the farm
surface. WaitListr Pro's rule is simple: nothing counts until an email is
verified, referral chains only carry weight when the referrer is verified,
and the public leaderboard exposes names only. Bot resistance: Cloudflare
Turnstile server verification (with a documented demo mode when you have no
Cloudflare account), a persistent replay ledger in Turso (the in-memory one
failed the moment requests hit a second instance — found in live testing),
and a DB-backed 5/min/IP rate limit for the same reason. Embeddable widget
that builds its iframe with DOM APIs; CSV export for owners. Stack: Next.js
16, Drizzle+Turso, Tailwind 4. Repo: https://github.com/webdevshayan/waitlistr-pro —
live: https://waitlistr-pro.vercel.app
