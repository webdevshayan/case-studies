# Kite — case study

**Problem.** URL shorteners look like a solved problem until you ask for the
numbers: a redirect that INSERTs into Postgres inside the request path has
tail latency that tracks the database, not the service. Kite's engineering
brief was the redirect path itself: 10k rps with p99 < 10 ms and zero lost
clicks.

**Constraints.** Rust on Vercel-adjacent hardware? No — Kite targets
docker-compose (Rust, Axum, Tokio, SQLx with compile-time-checked queries,
Redis), benchmarked with k6, built on 2-shared-vCPU sandboxes where the load
generator and the service fight for the same CPUs.

**Architecture.** One rule: the redirect handler never touches Postgres. It
`try_send`s a small event onto a bounded MPSC channel (spilling to memory when
full — never blocking, never dropping) and returns 302. A single background
worker drains channel + spill and `COPY`-batches into Postgres every 1,000
events or 1 second. Cache-aside redirect reads sit behind a singleflight layer
so a hot code's expiry does not stampede Postgres.

**The hard part.** Proving zero loss. The graceful-shutdown protocol (stop
accepting → drain channel → drain spill → final COPY → exit) is tested with a
gated sink: 80,000 events fired at a stalled worker fill the 65,536-event
channel and spill to memory; `flush_and_stop` then drains all 80,000. Second
lesson: Vercel's function tracer cannot see files loaded by path at runtime —
`playwright-core/browsers.json` and Chromium's `.br` archives ship via
`outputFileTracingIncludes` (learned while fixing z-multi's DeepSeek 500s).

**Numbers.** CI (4 vCPU, Redis): 9,999.7 rps sustained, p50 0.31 ms, p99
7.2 ms, 0/300,000 failures; miss path p99 3.2 ms; peak RSS 24 MB. On a
2-shared-vCPU sandbox the hit-path p99 degraded to 24 ms — reported as
measured. 42 tests; docker-compose smoke in CI.

**What I'd do differently.** Run k6 from a separate host; add aggregate
roll-up tables for stats at scale; disk-backed spill for sustained outages.

**Demo + repo.** https://github.com/webdevshayan/kite (docker-compose quickstart, benchmarks in k6/)
