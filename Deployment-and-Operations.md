# Deployment & Operations

## Provisioning on Cloudflare Free Tier (`cf` CLI)

Full step-by-step commands live in [`docs/DEPLOYMENT.md`](https://github.com/TitanHold/agent-intake/blob/main/docs/DEPLOYMENT.md). Summary workflow:

1. **Create D1 database & apply schema:**
   ```bash
   cf d1 create --name titanhold-agent-intake --primary-location-hint enam
   # Update the database UUID in cloudflare.config.ts
   CI=true cf d1 migrations apply <d1-database-uuid> --dir ./migrations < /dev/null
   ```
2. **Validate & deploy Worker:**
   ```bash
   npm test
   cf deploy --dry-run
   cf deploy
   ```
3. **Configure Worker secrets (never commit or echo raw values):**
   ```bash
   cf workers secrets update POW_SECRET --worker titanhold-agent-intake --type secret_text --text "$(openssl rand -hex 32)"
   cf workers secrets update ADMIN_TOKEN --worker titanhold-agent-intake --type secret_text --text "$(openssl rand -hex 32)"
   ```

## Optional `GITHUB_TOKEN` Fallback (Public-RO Fine-Grained PAT)

Default grounding uses `raw.githubusercontent.com` directly with zero tokens and zero rotation overhead. If CDN throttling or authenticated `api.github.com` (`5,000 req/hr`) is ever desired later:

1. Create a GitHub Fine-Grained PAT at `https://github.com/settings/personal-access-tokens/new` scoped strictly to **Public Repositories (read-only)** (zero write scopes, zero private repository access).
2. Upload it locally without exposing it in logs or chat:
   ```bash
   read -rsp "Public-RO GitHub PAT: " GH_PAT && echo
   cf workers secrets update GITHUB_TOKEN \
     --worker titanhold-agent-intake \
     --type secret_text \
     --text "$GH_PAT"
   unset GH_PAT
   ```

> [!CAUTION]
> Never reuse a full-scope `gh` CLI OAuth token (which carries `repo`, `workflow`, or `delete_repo` scopes) as a Worker secret.

## Cloudflare WAF Integration (`titanhold.ca`)

`intake.titanhold.ca` shares the `titanhold.ca` Free-plan zone with the static `titanhold.ca` Pages site:
- **`ceh_waf_1`:** Allows `POST` (`/v1/reports`, `/mcp`), `PATCH` (`/v1/admin/reports/*`), and `OPTIONS` exclusively when `http.host eq "intake.titanhold.ca"`, while keeping root `POST https://titanhold.ca/` blocked (`403`) and exploit probes (`/.env`, `/.git/`, scanner UAs) blocked across both hosts.
- **`ceh_waf_2..4`:** Include `intake.titanhold.ca` in `skip_hosts` so autonomous agents running on cloud ASNs or `python-requests`/`httpx`/`go-http-client` are not blocked by interactive `managed_challenge`, and exempt `/.well-known/agent-intake.json` across the zone.
- **`ceh_rl_1`:** Zone-wide Free-plan rate limit (`100 req / 10s` per IP) drops floods at the edge before Worker invocation.

A reference snippet is shipped in [`integrations/cloudflare-edge-hardening/titanhold-waf-snippet.json`](https://github.com/TitanHold/agent-intake/blob/main/integrations/cloudflare-edge-hardening/titanhold-waf-snippet.json).

## GitHub Companion Templates

Org-wide fallback guardrails in [`TitanHold/.github`](https://github.com/TitanHold/.github) complement the dedicated intake:
- `ISSUE_TEMPLATE/agent_report.yml` — directs autonomous agents to `https://intake.titanhold.ca` and enforces reporting-party disclosure + 64-char SHA-256 commit hashes on GitHub issues.
- `workflow-templates/agent-issue-guard.yml` — GitHub Actions check (pinned to commit SHAs) that validates 64-char SHA-256 commits on issues labeled `agent-submission`.

## Maintainer Triage CLI (`scripts/triage_pull.py`)

```bash
export TITANHOLD_INTAKE_ADMIN_TOKEN="<your-admin-token>"

# List staged reports across all channels (safely fenced Markdown)
python3 scripts/triage_pull.py --status staged

# Inspect private security queue only
python3 scripts/triage_pull.py --channel private_security --status staged

# Filter by disclosed locality or model
python3 scripts/triage_pull.py --execution-environment local --status all

# View reporting-party breakdown stats (/v1/admin/stats)
python3 scripts/triage_pull.py --stats

# Mark a report triaged
python3 scripts/triage_pull.py --set-status th_0123456789abcdef01 triaged
```
