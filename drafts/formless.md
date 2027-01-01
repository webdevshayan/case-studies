<!-- DRAFT — launch announcement, not published -->

# Formless: one script tag turns any static page into a form that lands in your Telegram

Formless is a form backend for static sites. Paste one script tag:

```html
<script src="https://formless-xi.vercel.app/embed.js" data-form-id="YOUR_FORM_ID"></script>
```

and the page grows a form. Submissions land in your Telegram (email optional) behind a spam filter, with a dashboard for review, spam scores and flags, CSV export, and a 50/month free quota.

No backend to wire. The embed is a static ~2.7KB gzipped script — no eval, no inline handlers, size enforced by a test that fails past budget — and it degrades to an iframe fallback on sites whose CSP would block it.

Spam handling is honest by design: every submission is stored with its score and flags — honeypot, URL/gibberish/velocity heuristics — and a score over 70 only suppresses the notification, never the record. You tune thresholds against data instead of wondering where the leads went.

Honest limitations: Telegram/email delivery needs your own bot or Resend token — until then submissions show "delivery pending" in the dashboard. Submits currently pay cross-region database latency (~1.3–1.7s), with co-location documented as the fix. Form creation is API-first for now; a dashboard create-form is coming.

- Live: <https://formless-xi.vercel.app>
- Code: <https://github.com/webdevshayan/formless>

Next up: a dashboard create-form, the WhatsApp channel (one new provider class behind the existing interface), LLM spam scoring behind an API key, and co-locating the database with the functions.
