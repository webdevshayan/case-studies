# KeyRotato — case study

**Problem.** Teams stack provider API keys (OpenAI, Anthropic, Gemini,
OpenRouter) across projects with no shared, safe way to use them: keys leak
into logs, one exhausted key breaks the flow, and there is no unified
OpenAI-compatible surface. KeyRotato is the gateway: encrypted keys at rest,
round-robin rotation, health-aware fallback, one endpoint.

**Constraints.** Next.js 16 on Vercel Hobby, Turso, AES-256-GCM with a
32-byte key from the environment, and live providers to verify against —
OpenRouter and Gemini keys standing in for OpenAI.

**Architecture.** The rotation engine is storage-agnostic (`EngineDb`) and
provider-agnostic (`callProvider` adapters: OpenAI-compatible for
openai/openrouter/gemini; native Anthropic messages mapping). `POST
/v1/chat/completions` infers the provider from the model or takes an
`x-kr-provider` header, tries up to 3 keys (LRU order persisted via
`last_used_at`), and writes one `request_log` row per attempt — key material
never crosses a log boundary.

**The hard part.** The failures that only live traffic shows. Vercel refused
to serve the first deployment ("Vulnerable version of Next.js detected") —
Next 15.1.3 had to be upgraded. Google signals a bad key with **400** (not
401) — the classifier had to learn auth-signalling 400s. And Google
geo-restrains free-tier keys by region: the same key 403s from one vantage and
completes from another, which the engine handles by simply being deployed
where the keys work. Serverless rotation also forced a design decision: the
round-robin cursor is persisted (`last_used_at` ordering), not in-memory.

**Numbers.** 20 tests (adapters, rotation, quota, engine fallback paths incl.
429 → quota-exceeded + fallback and 5xx → 60 s health backoff). Live:
OpenRouter completion in ~2.3 s round trip (upstream fetch ~1.0–1.3 s of it),
Gemini completion verified, replayed/invalid keys verified to fall back.

**What I'd do differently.** SSE streaming support; per-key model allowlists;
region-aligned Turso to cut the logging round trip.

**Demo + repo.** https://keyrotato.vercel.app · https://github.com/webdevshayan/keyrotato
