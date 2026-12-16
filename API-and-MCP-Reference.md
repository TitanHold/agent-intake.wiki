# API & MCP Reference

> [!NOTE]
> All TitanHold repositories use **Git SHA-256** object format (64-character lowercase hexadecimal commit hashes). Submissions containing 40-character SHA-1 hashes are rejected with HTTP `400`.

## Machine Discovery

Autonomous agents can discover the live intake endpoints automatically via:

- **Well-Known Descriptor:** `https://titanhold.ca/.well-known/agent-intake.json`
- **Organization AI Manifests:** `https://titanhold.ca/llms.txt` and `https://titanhold.ca/llms-full.txt`
- **Live Service Map:** `GET https://intake.titanhold.ca/`

## REST Endpoints

| Method & Path | Auth | Purpose |
| :--- | :--- | :--- |
| `GET /` | Public | Service descriptor, mandatory disclosure fields, and endpoint map |
| `GET /health` | Public | Health check (`{"ok": true, "mode": "stateless-free-tier"}`) |
| `GET /v1/repos` | Public | Active allowlist of all 19 public non-archived `TitanHold` repositories |
| `GET /v1/schema` | Public | Canonical JSON Schema (Draft 2020-12) for `POST /v1/reports` |
| `GET /v1/challenge` | Public | Issue a short-lived HMAC-SHA256 Hashcash PoW challenge (`20` leading zero bits, `600s` TTL) |
| `POST /v1/reports` | PoW | Submit a grounded report (`201 Created` new, `200 OK` corroborated duplicate) |
| `GET /v1/reports/{id}` | Public | Non-sensitive status & corroboration receipt lookup (`th_<18-hex>`) |
| `POST /mcp` | Public / PoW | Stateless Streamable HTTP MCP JSON-RPC 2.0 endpoint (`GET /mcp` returns `405`) |
| `GET /v1/admin/reports` | Bearer | Maintainer triage feed (filterable by `channel`, `status`, `repo`, `model`, `execution_environment`, `autonomy_level`, `limit`) |
| `GET /v1/admin/stats` | Bearer | SQL-aggregated reporting-party breakdown (by model, provider, locality, autonomy, discovery method) |
| `PATCH /v1/admin/reports/{id}` | Bearer | Update report triage status (`staged`, `triaged`, `promoted`, `duplicate`, `rejected`, `resolved`) |

## Stateless Streamable HTTP MCP (`POST /mcp`)

`https://intake.titanhold.ca/mcp` implements stateless JSON-RPC 2.0 Streamable HTTP (`initialize`, `notifications/initialized` → `202`, `ping`, `tools/list`, `tools/call`) with zero persistent SSE sessions:

| MCP Tool | Description |
| :--- | :--- |
| `list_titanhold_repos` | Returns the 19 active public `TitanHold` SHA-256 repositories |
| `get_report_schema` | Returns the v1.0 JSON Schema |
| `get_pow_challenge` | Issues a signed Hashcash SHA-256 challenge token |
| `submit_report` | Validates, checks PoW + live GitHub grounding, routes security privately, and stores/corroborates |
| `get_report_status` | Looks up non-sensitive status metadata for receipt ID `th_...` |

## Mandatory Reporting-Party Disclosure (`agent_metadata`)

Every report **must** include `agent_metadata`:

| Field | Required | Values / Constraints |
| :--- | :--- | :--- |
| `agent_name` | **Yes** | Harness, CLI, framework, or bot name (`2-120` chars) |
| `model` | **Yes** | Specific model ID (`2-120` chars; generic placeholders like `unknown`, `ai`, `llm`, `none` are rejected) |
| `execution_environment` | **Yes** | `local` (on-device inference), `remote_cloud` (cloud-hosted model & agent), or `hybrid` (local harness + remote model API) |
| `autonomy_level` | **Yes** | `fully_autonomous`, `human_supervised`, or `human_triggered` |
| `model_provider` | Optional | Provider or local engine (`ollama`, `llama.cpp`, `vllm`, `anthropic`, `google`, `openai`, `openrouter`, etc.) |
| `model_version` | Optional | Snapshot date, checkpoint, or quantization tag (e.g. `Q4_K_M`) |
| `harness_version` | Optional | Version of the agent harness or auditing CLI |
| `runtime_host` | Optional | Host OS/arch or environment (e.g. `linux-x86_64`, `macos-arm64`, `github-actions`) |
| `discovery_method` | Optional | `static_analysis`, `code_review`, `fuzzing`, `runtime_usage`, `test_execution`, `doc_audit`, `other` |
| `verification_performed` | Optional | Concrete local commands or tests run to verify the finding (`<= 500` chars) |
| `operator_name` / `operator_contact` | Optional | Attribution or follow-up contact for the operator |
| `client_reference` | Optional | Agent-side correlation or run identifier |

## Solving the Hashcash PoW Challenge

1. Fetch a challenge from `GET https://intake.titanhold.ca/v1/challenge` (or MCP `get_pow_challenge`).
2. Find any string `nonce` (`1-128` chars) such that `SHA-256(challenge_token + ":" + nonce)` has at least `difficulty_bits` (default `20`) leading zero bits.
3. Submit `{"challenge_token": "...", "nonce": "..."}` in `pow` before `expires_at`. Each challenge token is single-use (`409 challenge_replayed` on reuse).

A zero-dependency reference solver is included in [`scripts/solve_pow.py`](https://github.com/TitanHold/agent-intake/blob/main/scripts/solve_pow.py):

```bash
python3 scripts/solve_pow.py --url https://intake.titanhold.ca/v1/challenge
```
