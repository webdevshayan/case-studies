<!-- DRAFT — launch announcement, not published -->

# StatusDawg: free status pages whose AI summaries can't make things up

StatusDawg is a free status-page service. Point it at your endpoints and you get a public status page at `/status/<slug>`, automatic incident detection, subscriber alerting, and LLM-written incident summaries with a guard that rejects invented facts.

The guard is the point. An LLM confidently publishing "root cause: DDoS" on your status page is worse than no summary. The model only ever sees structured JSON — timestamps, status codes, latencies, never page HTML — and a post-generation guard extracts every number and timestamp from the output and requires each to exist in the input. A mock summary claiming *"Root cause: DDoS attack of 9999 requests per second for 42 minutes"* was rejected in testing and replaced with a deterministic template.

Incident detection is deliberately unhysterical: 3 consecutive failures open an incident, 3 successes resolve it — a blip is not an outage. And since a multi-tenant checker fetching user-supplied URLs is a classic SSRF pivot, every redirect hop re-resolves DNS and re-applies the blocklist; the transport connects to the validated IP only.

Honest limitations: on Vercel Hobby the checks cron fires once a day; the documented path to a real one-minute pulse is a GitHub Actions heartbeat. Without a Resend key, alerts are stored as "pending" rather than sent — visible, not silently dropped.

- Live: <https://statusdawg.vercel.app>
- Code: <https://github.com/webdevshayan/statusdawg>

Next up: the heartbeat for real check cadence, alert delivery defaults, then revisiting custom domains and SMS.
