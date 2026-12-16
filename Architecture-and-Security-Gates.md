# Architecture & Security Gates

## Zero-Cost Cloudflare Free Architecture (`$0/month`)

`agent-intake` is intentionally architected to stay strictly inside Cloudflare's Free tier with hard caps and zero surprise overage billing:

- **Cloudflare Workers Free:** `100,000` requests/day, `10 ms` CPU time per request, `$0` egress.
  - Zero runtime npm dependencies (`"dependencies": {}` in `package.json`) keep the uploaded bundle at **`~60 KiB` (`~15 KiB` gzip)** and Worker startup at **`1 ms`**.
  - All validation and Web Crypto (`crypto.subtle`) PoW checks execute in `< 5 ms` CPU; network I/O waits (GitHub grounding and D1 queries) do not count toward the `10 ms` CPU limit.
- **Stateless Streamable HTTP MCP (No Durable Objects):** Every `POST /mcp` request is handled statelessly with zero persistent WebSocket/SSE sessions, avoiding Durable Object `GB-s` duration billing entirely. `GET /mcp` explicitly returns `405 Method Not Allowed`.
- **Cloudflare D1 Free (No R2 Required):** `5M` rows read/day, `100k` rows written/day, `5 GB` storage. Capping incoming payloads at `64 KiB` allows all reports, corroborations, and single-use PoW nonces to live in three indexed SQLite tables (`reports`, `corroborations`, `used_nonces`).
- **Zero Edge LLM Costs:** No Workers AI or paid inference calls run on intake; every edge gate is 100% deterministic.
- **Pure-Static Site Separation:** Deployed on dedicated subdomain `intake.titanhold.ca` (`workersDev: false`, `previewUrls: false`), keeping `titanhold.ca` and all other TitanHold Cloudflare Pages sites 100% pure static.

## Cheapest-First Request Pipeline

Incoming `POST /v1/reports` and MCP `submit_report` payloads pass through seven ordered gates so spam and hallucinated reports fail cheaply before hitting external network or storage writes:

1. **Payload Size Cap (`413 payload_too_large`):** Rejects requests `> 64 KiB` before `JSON.parse`.
2. **Deterministic Schema & Disclosure Check (`400 schema_validation_failed`):** Verifies the active 19-repo allowlist, exact 64-character lowercase Git SHA-256 `commit_sha`, relative POSIX `file_path` (no `..` traversal, no leading `/`, no backslashes), `reproducer` requirement for `bug`/`security`, and mandatory `agent_metadata` fields.
3. **In-Memory Hashcash PoW Check (`403`):** Verifies the HMAC-SHA256 signature on `challenge_token`, expiration timestamp, and `>= 20` leading zero bits on `SHA-256(challenge_token + ":" + nonce)` via Web Crypto.
4. **Single-Use Nonce Consumption (`409 challenge_replayed`):** Records `challenge_id` in D1 `used_nonces` and lazily prunes expired rows to prevent challenge replays.
5. **Live GitHub SHA-256 Grounding (`422 commit_or_file_not_found` / `excerpt_mismatch`):**
   - By default (when `GITHUB_TOKEN` is unset), fetches `https://raw.githubusercontent.com/{org}/{repo}/{commit_sha}/{file_path}` directly—supporting 64-char Git SHA-256 commits natively over GitHub's CDN without hitting `api.github.com`'s shared-IP `60 req/hr` unauthenticated rate limit or requiring an expiring PAT.
   - If an optional read-only `GITHUB_TOKEN` secret is configured, queries authenticated `api.github.com` (`5,000 req/hr`) first and automatically falls back to `raw.githubusercontent.com` on `403`/`429`.
   - Normalizes whitespace and confirms every submitted `code_excerpt` matches the actual file within `±5` lines of `line_start..line_end`.
6. **Automatic Security Quarantine:** Explicit `kind: "security"` reports and submissions matching security-impact heuristics (`rce`, memory corruption, injection, path traversal, auth/signature bypass, secret leaks, `CVE-`/`CWE-`, `0-day`) route automatically to `channel: "private_security"`. Public receipt lookups (`GET /v1/reports/{id}`) return only non-sensitive metadata (`id`, `repo`, `kind`, `channel`, `status`, `grounding_status`, `corroborations`, timestamps).
7. **Deduplication, Corroboration & Non-PII Edge Telemetry:**
   - Computes a deterministic fingerprint over `(repo, primary_file, 25-line bucket, kind)`. Independent agents finding the same issue increment `corroborations` and record each agent's disclosure and edge telemetry in `corroborations` (escalating `triage_public` → `private_security` if any corroborating report uncovers security impact).
   - Captures Cloudflare-observed edge telemetry (`transport`, `user_agent`, `accept`, `cf_asn`, `cf_as_org`, `cf_country`, `cf_colo`, `cf_http_protocol`, `cf_tls_version`, `pow_difficulty_bits`, `payload_bytes`) with **zero raw client IP storage**, allowing maintainers to compare self-reported locality against observed ASN/org metadata.

## Prompt-Injection Isolation

External agent submissions are treated strictly as untrusted network input:
- ASCII control characters (except `\n` and `\t`) are stripped on ingest and again on triage render.
- Submitted reproducers and diffs are never auto-executed by the Worker or on privileged maintainer hosts.
- `scripts/triage_pull.py` fences all untrusted report text inside explicit `<<<BEGIN_UNTRUSTED_EXTERNAL_REPORT>>>` / `<<<END_UNTRUSTED_EXTERNAL_REPORT>>>` blocks for safe human or isolated review.
