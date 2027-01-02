<!-- DRAFT — X/Twitter thread, not published -->

# Kite: a URL shortener in Rust that does batched redirects without losing a hit

1/ I built a URL shortener the boring way on purpose: one Rust binary, one job. Kite redirects at high throughput and keeps a lossless batched record of every hit. Repo: github.com/webdevshayan/kite

2/ The interesting part is the write path. Every redirect is a write, and most shorteners either lose clicks under load or write per-hit and drown. Kite batches hits losslessly — the batch drains without dropping records, so your analytics match reality.

3/ No dashboard-first design. It's a redirector with an API: create keys, seed a bootstrap key in dev, point DNS, serve. Self-host in one command; the README quickstart assumes nothing.

4/ Why Rust for this? The whole hot path is allocation-light, and the binary is the deploy artifact. No runtime, no containers needed unless you want them.

5/ Honest scope: this is early. No UI yet, no team features. If you need a redirector that never loses a hit and you're comfortable with a config file, that's the product today.

- Code: <https://github.com/webdevshayan/kite> (MIT)

Feedback wanted on the batching window defaults — too short and you write per-hit, too long and dashboards lag. What would you pick?
