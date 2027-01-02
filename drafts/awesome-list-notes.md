<!-- DRAFT — awesome-list submission notes, not published. Submit only after each project has a live demo or a working quickstart video. -->

# Awesome-list submission notes (working file)

Ground rules before submitting anything: the repo must have a working quickstart that a stranger can run in under five minutes, an honest README, MIT license, and no placeholder claims. Every submission below was checked against its README on 2027-01-02.

## awesome-selfhosted (PR target)

1. **Sentinel** — always-on AI agent platform with browser automation. Self-hosted, MIT. Strength: the runbook-style docs. Gap to fix first: the README quickstart assumes a running Vercel project; add a docker-compose or plain-node path so it runs without a Vercel account.
2. **Inboxzeroer** — email triage agent over IMAP (classify, label, archive). Self-hosted, MIT. Gap to fix first: README is 235 bytes; the quickstart lives only in docs/. Lead with the quickstart.
3. **Statusdawg** — free status pages with AI-written incident summaries. Live at statusdawg.vercel.app with a public /health. Strongest candidate of the three.
4. **Formless** — one script tag turns any static page into a Telegram-backed form. Live, /health exposed, size budget enforced by a test. Strong candidate.

## awesome-flutter

1. **gork** — personal AI OS for Android (Flutter app + daemon + mind). MIT. Gap to fix first: hold until the signing-key rotation (issue #51) ships a clean release; awesome-flutter reviewers check release hygiene.

## awesome-nextjs (maybe)

1. **Beacon** — AI-search visibility auditor. Strong docs, vitest suite, secret scanning in CI. Consider after the open review findings (#42-48) are closed.

## Notes on process

- One submission per list per week; wait for maintainer feedback before the next.
- If a submission is declined, ask why, fix that, resubmit once. No relitigating.
- Stars are a lagging indicator. The submission checklist above is the leading one.
