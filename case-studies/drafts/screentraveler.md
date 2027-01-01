# X thread (5 tweets)

1/ I wanted to know the moment a page changed — restocks, price drops,
status flips. Every tool was a toy (no rendering) or enterprise-priced. So I
built ScreenTraveler: a real-browser agent for consumers.
https://github.com/webdevshayan/screentraveler

2/ The engineering centerpiece: the redirect… the *check* path never blocks.
Scheduled runs fan out to fetch+cheerio or real Chromium (screenshots
included), and the click/page diff pipeline never loses an event — it spills
to memory instead of blocking, then COPY-batches into Turso.

3/ The ethical line: captchas are reported, never bypassed. If a page throws
a challenge, you get "blocked by captcha" and the watch pauses. No bypass
code exists anywhere in the repo — and there are tests proving the report
path.

4/ Security details people skip: SSRF blocklist with eager DNS resolution (15
malicious URL shapes tested), CSS-selector-only inputs (no JS eval), session
profiles encrypted with AES-256-GCM, and IDOR tests where user B cannot touch
user A's watches.

5/ Live now: https://screentraveler.vercel.app — add a watch, run it, see the
diff + screenshot. Repo: https://github.com/webdevshayan/screentraveler

# Show HN title
Show HN: ScreenTraveler – a captcha-honest real-browser watcher with a lossless diff pipeline

# Show HN body
I built a consumer watch agent where the interesting problems were all
serverless-shaped: scheduled real-browser checks on a platform whose crons
are daily-only (solved with a scheduled GitHub Actions runner), state that
must survive instance scattering (replay ledgers + rate counters moved into
Turso), and an ethical constraint — captcha pages are reported and the watch
pauses; there is no bypass code. The check engine is storage-agnostic, so the
42 tests drive full watch cycles against an in-memory fake and real Turso.
SSRF blocklist, CSS-only selectors, AES-GCM session profiles, IDOR tests at
the service layer. Stack: Next.js 16, Drizzle+Turso, Playwright+Chromium
(lazily imported, with the file-tracing fix that keeps Vercel bundles whole).
Repo: https://github.com/webdevshayan/screentraveler — live:
https://screentraveler.vercel.app
