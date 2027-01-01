<!-- DRAFT — launch announcement, not published -->

# InboxZeroer: an email triage agent that reads less of your inbox than you do

InboxZeroer is a self-hosted, single-user email triage agent over IMAP. It syncs unread mail, classifies it against a label vocabulary you define using an LLM, drafts replies for your approval, and posts a daily digest. It never sends anything — a test gate asserts no outbound-email path exists in the codebase; approving a draft puts text on screen to copy out.

The design constraint: the LLM should see as little of your mail as possible. The only data that leaves the box is sender, subject, and a 280-character snippet, cut in memory and discarded. The database has no body column — a test plants a marker past character 280, runs a sync, then scans the full DB dump and asserts zero matches. Transport-intercept tests assert the exact payload shape.

Plus: IMAP passwords encrypted at rest with AES-256-GCM, AAD-bound to the account row (a stolen dump is useless without the key), and check-first connection — a bad host never gets saved.

Honest limitations: built against a fixture IMAP server — the unreachable-host path is verified live, but a real-provider sync hasn't run end-to-end yet. The daily digest needs your own Telegram bot token (dashboard fallback otherwise) and runs at most once a day on Hobby cron. Classification sees snippets, not bodies.

- Live: <https://inboxzeroer.vercel.app>
- Code: <https://github.com/webdevshayan/inboxzeroer>

Next up: a real-IMAP end-to-end run, an email digest sink behind the existing pipeline, and a friendlier rules editor.
