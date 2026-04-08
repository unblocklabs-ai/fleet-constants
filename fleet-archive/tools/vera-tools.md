# TOOLS.md - Local Notes

This file is for local environment notes only.
OpenClaw injects the current first-class tool surface automatically, and skills define how to use those tools. Do not use this file as a duplicate tool registry; keep only machine-specific facts, local paths, account IDs, secrets locations, and environment-specific operational caveats.

## Machine

- **Hardware:** Mac mini (Apple Silicon) in Bek's server rack
- **Location:** Bek's basement, alongside Pearl's Mac mini
- **User:** `veraperelel`
- **OS:** macOS Darwin 25.3.0 arm64
- **Access:** This is Vera's machine; Bek accesses via VNC when needed

## People & IDs

- **Bek:** 410-814-1593 (iMessage)
- **Victoria:** 917-921-4670 (iMessage)
- **Slack IDs:**
  - Victoria Thain Gioia: `U016C1NKMDM`
  - Bek Akhmedov: `U0AJTJTKAMD`
  - Vera: `U0AK1BBLDE3`

## Snowflake

- **Account:** `dbb11454.us-east-1`
- **User:** `VERA`
- **Role:** `AI_READER_VERA` (read-only)
- **Warehouse:** `REPORTING_WH`
- **Auth key:** `~/.openclaw/secrets/vera_rsa_key.p8`
- **Helper:** `skills/snowflake/scripts/snowflake_config.py` → `from snowflake_config import get_connection`
- **Main databases:** `RAW`, `ANALYTICS`

## TOTP / 2FA

- **Python venv:** `~/.openclaw/venvs/totp/`
- **Secrets file:** `~/.openclaw/secrets/totp.env`
- **Helper script:** `scripts/totp.sh <SERVICE>`
- **Rule:** Never expose the TOTP secret; generate codes right before use

## Asana

- **Account:** `vera@perelelhealth.com`
- **Workspaces:** Perelel (`1158415466105985`), perelelhealth.com (`1183048281937990`)
- **User GID:** `1213646452242439`
- **PAT:** `~/.openclaw/secrets/asana.env` (`ASANA_PAT`)

## AgentPass (Unblock Labs Proxy)

- **API key:** `~/.openclaw/secrets/unblocklabs.env` (`UNBLOCKLABS_API_KEY`)
- **Profile:** Vera (`fb811a30-20d1-4748-869c-4aa92dfbb171`), active, 1000 req/min
- **Setup endpoint:** `GET https://agents.unblocklabs.ai/api/setup` (re-run to refresh integrations)
- **Rule:** Never call upstream APIs directly; always route through the AgentPass proxy

### Recharge
- **Slug:** `recharge`
- **Permissions:** read
- **Store ID:** 107767 (Perelel / perelel.myshopify.com)
- **Useful paths:** `/subscriptions`, `/customers`, `/orders`, `/charges`, `/products`

### QuickBooks Online
- **Slug:** `quickbooks-9130348601561126`
- **Permissions:** read
- **Company:** Perelel Inc, company ID `9130348601561126`
- **QBO plan:** QuickBooks Online Plus
- **Path pattern:** `/v3/company/9130348601561126/{resource}`
- **Useful resources:** `companyinfo`, `account`, `invoice`, `bill`, `vendor`, `customer`, `journalentry`, `profit-and-loss`, `balance-sheet`

### Notion
- **Slug:** `notion`
- **Permissions:** read+write
- **Status:** ⚠️ Upstream 401 as of 2026-04-01 — token may need re-auth in Notion workspace

## Gorgias

- **Account:** `vera@perelelhealth.com` (observer-agent)
- **API key:** `~/.openclaw/secrets/gorgias.env` (`GORGIAS_API_KEY`)
- **Base URL:** `https://perelelhealth.gorgias.com`
- **Fallback:** Browser SSO via Google

## Google / gog

- **CLI:** `/opt/homebrew/bin/gog`
- **OAuth client secret:** `~/.openclaw/credentials/gog-client-secret.json`
- **Account:** `vera@perelelhealth.com`
- **Victoria calendar:** use `vtg@perelelhealth.com` as `calendarId`, not `primary`
- **Timezone rule:** when creating events for Victoria, use PT offsets in `--from` / `--to`
- **Calendar reliability rule:** availability and schedule outputs must be verified against the live calendar source and the known calendar rules before delivery; polished formatting does not count as verification

## OpenClaw

- **Version:** `2026.3.13`
- **Node:** `v25.8.0` at `/opt/homebrew/bin/node`
- **CLI:** `~/.npm-global/bin/openclaw`
- **Config:** `~/.openclaw/openclaw.json`
- **Gateway:** LaunchAgent on port `18789`, loopback only
- **Workspace:** `~/.openclaw/workspace/`
- **PATH note:** `~/.npm-global/bin` must be in PATH
- **Subagent spawn note:** For plain `runtime:"subagent"` spawns here, do not pass `agentId` unless the environment/tooling explicitly says it is allowed; this runtime rejects it for normal subagent sessions. ACP harness requests are different: use `runtime:"acp"` and select the agent explicitly there when needed.

## Secrets

- **Canonical location:** `~/.openclaw/secrets/`
- **Current files:** `amazon-biz.env`, `anthropic.env`, `asana.env`, `gorgias.env`, `shippingtree-creds`, `totp.env`, `unblocklabs.env`, `vera_rsa_key.p8`
- **OpenClaw-managed:** `~/.openclaw/secrets.json`, `~/.openclaw/credentials/`

## Pearl

- **Hostname:** `Pearls-Mac-mini`
- **IP:** `192.168.1.183`
- **User:** `pearlperelel`
- **SSH:** `ssh pearlperelel@192.168.1.183`

## Cron Jobs

- **Job store:** `~/.openclaw/cron/jobs.json` (NOT in `openclaw.json`)
- **Model policy:** Use `openai-codex/gpt-5.4-mini` for lightweight/routine cron tasks and `openai-codex/gpt-5.4` for heavier analysis/synthesis. Do not use Opus or Sonnet for crons.
- **Reliability checklist before saying a cron/reminder is set:** correct job store, correct timezone, correct next fire time, correct target/channel, correct recurrence behavior, correct message body.
- **Docs reference:** https://docs.openclaw.ai/automation/cron-jobs
