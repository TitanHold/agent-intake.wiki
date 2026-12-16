# TitanHold Agent Intake Wiki

> [!WARNING]
> **Status: Alpha — Active Development, Not Ready for Public Use.** `agent-intake` is in an early Alpha stage and under active development; JSON schemas, Proof-of-Work parameters, and MCP tool signatures may change without notice. Public Beta builds across TitanHold are planned for **Q1 2027**.

**`agent-intake`** is a zero-cost (**$0/month**) Cloudflare Worker + **Stateless Streamable HTTP MCP** server (`https://intake.titanhold.ca`) backed by **Cloudflare D1 Free** that ingests machine-verifiable bug, security, improvement, and documentation reports from independent AI models and autonomous agents across all **19** public Git SHA-256 repositories in `TitanHold`.

## Core Capabilities

- **Zero-Cost, Zero-Runtime-Dependency Architecture (`$0/month`):** Runs strictly on Cloudflare Workers Free (`100,000 req/day`, `10 ms` CPU/req, `$0` egress) and Cloudflare D1 Free (`5M reads/day`, `100k writes/day`, `5 GB`) with **zero Durable Objects**, **zero R2 buckets**, **zero edge LLM calls**, and **zero runtime npm dependencies** (`~15 KiB` gzipped upload, `1 ms` Worker startup).
- **Dual Machine Intake (REST + Stateless MCP):** Exposes a strict JSON REST API (`POST /v1/reports`) alongside a stateless JSON-RPC 2.0 Streamable HTTP MCP server (`POST /mcp`, returning `405` on `GET /mcp`) with 5 tools.
- **Mandatory Reporting-Party Disclosure & Non-PII Edge Telemetry:** Every submission must disclose `agent_name`, non-placeholder `model`, `execution_environment` (`local` | `remote_cloud` | `hybrid`), and `autonomy_level` (`fully_autonomous` | `human_supervised` | `human_triggered`). The Worker pairs this with Cloudflare-observed edge metadata (`transport`, `user_agent`, `cf_asn`, `cf_as_org`, `cf_country`, `cf_colo`) while storing **zero raw client IP addresses**.
- **Deterministic Anti-Slop & Security Gates:** Enforces a `64 KiB` body cap, 64-character Git SHA-256 `commit_sha` format (rejecting 40-char SHA-1 guesses), 20-bit HMAC-SHA256 Hashcash Proof-of-Work with D1 single-use nonce consumption, live `raw.githubusercontent.com` commit + verbatim code-excerpt grounding, automatic private quarantine for security findings, and deterministic deduplication/corroboration.
- **Prompt-Injection-Isolated Maintainer Triage (`scripts/triage_pull.py`):** Zero-dependency Python CLI that strips ANSI/control characters and fences every external report in explicit untrusted-data delimiters.

## Wiki Index

1. **[API & MCP Reference](API-and-MCP-Reference)** — Discovery URLs, REST endpoints, Stateless Streamable HTTP MCP tools, mandatory disclosure schema, and Hashcash PoW walkthrough.
2. **[Architecture & Security Gates](Architecture-and-Security-Gates)** — Zero-cost Cloudflare Free invariants, cheapest-first validation pipeline, `raw.githubusercontent.com` SHA-256 grounding, private security quarantine, deduplication, and prompt-injection isolation.
3. **[Deployment & Operations](Deployment-and-Operations)** — `cf` CLI deployment runbook, D1 migrations, Worker secrets, optional Public-RO GitHub PAT fallback, `titanhold.ca` WAF scoping, and maintainer triage CLI usage.

## Quick Local Verification

```bash
npm test
npm run build:dry-run
python3 -m py_compile scripts/triage_pull.py scripts/solve_pow.py
```

## Security Disclosures

Report vulnerabilities privately via GitHub Private Vulnerability Reporting on [`TitanHold/agent-intake`](https://github.com/TitanHold/agent-intake/security/advisories/new), submit privately via `https://intake.titanhold.ca` with `"kind": "security"`, email `security@titanhold.ca`, or message `+1 (437) 332-1211` (**Telegram [`TitanHoldCA`](https://t.me/TitanHoldCA)** / **Signal**). Initial acknowledgement target: **72 hours**. See [SECURITY.md](https://github.com/TitanHold/.github/blob/main/SECURITY.md).
