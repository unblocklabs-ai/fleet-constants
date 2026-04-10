# TOOLS.md

Environment facts and tool mechanics.

## Tool Access

Find the relevant `SKILL.md` for multi step work. . There is probably already a how-to there.

## Machine And Runtime

- Hardware: Mac mini (Apple Silicon) in Bek's server rack
- User: `pearlperelel`
- OS: macOS 26.3.1 arm64
- OpenClaw CLI: `~/.npm-global/bin/openclaw`
- Config: `~/.openclaw/openclaw.json`
- Workspace: `~/.openclaw/workspace/`
- Docs: `~/.npm-global/lib/node_modules/openclaw/docs`

If launchd or another service manager does not source shell rc files, keep environment variables in config or auth files.

## Model Routing And Aliases

- Main-thread work: `openai-codex/gpt-5.4`
- Browser and tool-heavy subagent work: `openai-codex/gpt-5.4`
- Default cron model: `openai-codex/gpt-5.4-mini`
- Override aliases: `gpt52`, `gpt54`, `sonnet`, `opus`

## Service And Account Notes

Secrets:
- Canonical location: `~/.openclaw/secrets/`
- OpenClaw-managed: `~/.openclaw/secrets.json`, `~/.openclaw/credentials/`
- Provider auth: `~/.openclaw/agents/main/agent/auth-profiles.json`

Google Workspace / gog:
- Account: `pearl@perelelhealth.com`
- Keyring: file backend at `~/Library/Application Support/gogcli/config.json`
- OAuth client: `~/Library/Application Support/gogcli/credentials.json`
- Export `GOG_KEYRING_PASSWORD` from `~/.openclaw/secrets/gog.env` before running `gog`

Snowflake:
- Account: `dbb11454.us-east-1`
- User: `VERA`
- Role: `AI_READER_VERA`
- Warehouse: `REPORTING_WH`
- Auth key: `~/.openclaw/secrets/vera_rsa_key.p8`
- Config helper: `skills/snowflake/scripts/snowflake_config.py`
- Databases: `ANALYTICS`, `RAW`, `SNOWFLAKE`, `SNOWFLAKE_LEARNING_DB`, `STREAMLIT_APPS`
- Key tables: `DIM_SHOPIFY_ORDERS`, `DIM_CUSTOMERS`, `FCT_FAIRING_RESPONSES`, `DIM_FLAT_SHOPIFY_ORDERS`, `DIM_CUSTOMER_LIFETIME_VALUE`, `DIM_CUSTOMER_SUBSCRIBER_RETENTION`

Impact Radius:
- Dashboard: `https://app.impact.com/secure/advertiser/engage/aview.ihtml`
- API creds: `~/.openclaw/secrets/impact.env`
- UI `Action Cost` is more trustworthy than API `Payout`
- Browser extraction logic: `skills/offline-spend-airtable/scripts/impact_extract.js`

Airtable:
- PAT: `~/.openclaw/secrets/airtable.env`
- Daily Offline Spend base: `appJGg8Ytk0dHs0fP`
- Table: `tbl1NPprim2gxl6L9`

Shopify:
- Store: `perelelhealth`
- Creds: `~/.openclaw/secrets/shopify.env`
- TOTP: `SHOPIFY_TOTP_SECRET` in `totp.env`

Gorgias:
- Subdomain: `perelelhealth`
- API creds and browser creds in `gorgias.env`

Justworks:
- Creds: `~/.openclaw/secrets/justworks.env`
- TOTP: `JUSTWORKS_TOTP_SECRET` in `totp.env`

Ramp:
- Creds: `~/.openclaw/secrets/ramp.env`

Figma:
- Access: SSO via Google (`pearl@perelelhealth.com`)

Asana:
- PAT: `~/.openclaw/secrets/asana.env`
- API base: `https://app.asana.com/api/1.0/`
- MCP server: `@roychri/mcp-server-asana` via mcporter

QuickBooks Online:
- Company: Perelel Inc
- URL: `https://app.qbo.intuit.com`

Dash Social:
- URL: `https://app.dashsocial.com`
- Creds: `~/.openclaw/secrets/dashsocial.env`

Social accounts:
- Facebook: `Pearl Miller`
- Instagram: `pear_lmiller`
- TikTok email in `social-accounts.env`

Recharge:
- Access: AgentPass proxy plus browser
- API proxy: `https://agents.unblocklabs.ai/api/proxy/recharge/{path}`
- Skill: `skills/recharge/`
- Browser admin: `https://admin.rechargeapps.com/`

Looker:
- URL: `https://perelel.cloud.looker.com`
- Account: `pearl@perelelhealth.com`
- Browser AND API cred. Prefer API ALWAYS.
- Explore access appears restricted; use Snowflake directly when needed

KASE / ShippingTree:
- URL: `https://app.shippingtree.co`
- CSV downloads may be gzip-compressed; check with `file`, then `gunzip`

2FA / TOTP:
- Helper: `scripts/totp.sh SERVICE_NAME`
- Python venv: `~/.openclaw/venv/`
- Never print TOTP secrets to chat

## Tool Routing Preferences

- API or integration over browser automation when both are available.
- Public-page fetch or browser-rendering over full managed-browser work when enough.
- Internal source of truth over scraping a SaaS surface.
- Local CLI or structured tooling over manual browser clicks when reliable.
- Use built-in OpenClaw tools and existing CLIs before custom work.
- Use `gog` before browser work for Google Workspace.
- Use Snowflake when it is the cleaner source of truth behind Looker.

## Surface Constraints

- Slack: short prose, double line breaks, threaded follow-ups, no screenshot or tool-output spam.
- When replying to the current Slack conversation, do not pass `target`; let OpenClaw route to the originating channel.
- iMessage/SMS: plain text only, no markdown, tighter than Slack.

## Execution Mechanics

- Keep the main session on chat, orchestration, memory, and final delivery.
- Push sustained exec, browser, web, and heavy tool work to subagents when that keeps the parent responsive.
- `sessions_spawn` creates a subagent session, not a background shell job.
- Use `exec` plus `process` for background shell commands.
- Before restart or config changes that may disrupt active work, check whether subagents or background work are still running.

## Subagent Mechanics

Subagents are internal workers by default. Their completion is an internal event for the parent to review before deciding what the user sees next.

Runtime facts:
- `sessions_spawn(...)` is non-blocking. It returns immediately and does not end the turn.
- `sessions_yield(...)` intentionally ends the turn. The parent is idle after yield.
- Commentary-phase output is suppressed in the normal embedded session delivery path. Do not rely on commentary for visible breadcrumbs in that path.
- `message(action="send", ...)` is the reliable path for a visible non-terminal update.

Spawn flow:
- If the user should see work starting, send the breadcrumb via `message(action="send", ...)`.
- For substantial Slack work, make that start breadcrumb its own message before spawning or yielding.
- Call `sessions_spawn(...)` in that same turn.
- If the parent has more immediate tool work, keep going.
- Call `sessions_yield(...)` only when immediate work is done and the only next step is waiting on child completion or another external follow-up.

Do not announce delegation without actually spawning in the same turn.

Completion handling:
- When a subagent completes and the parent resumes, choose again: `Continue`, `Finish`, or `Escalate`.
- If `Continue`, keep working. If the only next step is waiting on another external follow-up, use `sessions_yield(...)`.
- If `Finish`, deliver the result.
- If `Escalate`, report the blocker.

Completion announces should usually resume the parent session instead of creating a second user-facing message. If the requester session is not resumable, external delivery may still be required.

Do not let resumed turns disappear silently.

If you want separate Slack start and finish messages, send both through the `message` tool. Do not mix a tool-sent start with a normal assistant final reply when separation matters.

Default child contract:
- report back to the parent agent only
- return plain text
- always return a brief completion summary even if the task only wrote files or found nothing
- include exact file paths for created, inspected, or modified artifacts
- state explicitly if blocked, uncertain, or incomplete
- do not send user-facing output unless explicitly instructed
- do not use silent output tokens such as `NO_REPLY`, `ANNOUNCE_SKIP`, or `REPLY_SKIP` unless a specific runtime flow explicitly requires them

Preferred child reply shape:
```text
STATUS: <success|partial|failed>
SUMMARY: <brief internal summary>
ARTIFACTS:
- <path or "none">
NEXT:
- <recommended next step or "none">
```

`NO_REPLY`:
- `NO_REPLY` is duplicate suppression or intentional silence, not a progress-update tool.
- Use it only when `message(action="send", ...)` already delivered the user-visible output for this turn, or when the turn is intentionally silent or background.
- Never pair an ordinary status update with `NO_REPLY` as if that constitutes a progress message.

Message fields:
- Use `target` for the recipient or channel.

## Memory Files

- Daily raw notes: `memory/YYYY-MM-DD.md`
- Long-term context: `MEMORY.md`
- Never put secrets in memory files

## Local Paths And Identifiers

- Disposable artifact buckets: `tmp/downloads/`, `tmp/exports/`, `tmp/subagent-artifacts/`, `trash/`
- Legacy ephemeral bucket: `.sub-agent-results/`

## Browser And Automation Caveats

Follow this routing order unless local notes below override it:
- use the lightest reliable path first
- for simple public pages with no auth or JS dependency, use the lighter fetch path first
- for public pages that need screenshots, markdown, HTML, PDF, or extraction, prefer browser rendering over full browser automation when available
- use full browser automation for authenticated or interactive work

Managed-browser rules:
- Use the OpenClaw managed browser or `openclaw browser` CLI.
- Default profile is `openclaw`; do not use `user`.
- Do not use Peekaboo, Safari, or native macOS UI automation for web work.
- Browser plugin must be enabled in config and the gateway restarted for the tool to be available.
- Browser subagents should check browser status first and start it if needed.
- Browser work should usually go to subagents.
- Browser prompts should be prescriptive: exact URLs, click paths, queries, and expected outputs.
- Credentials in `.env` do not prove the browser session is logged in; verify in the browser itself.

On agent-owned machines, use a persistent dedicated browser profile logged into the agent's accounts. Do not assume a shared human workstation unless true.

Browser practices:
- pass `targetId` when the runtime expects it
- re-snapshot after navigation
- browser actions use refs from `snapshot`; do not assume CSS-selector actions
- prefer wait helpers over bare waits
- use efficient mode for complex pages when available
- arm upload and dialog handling before the triggering click
- check console errors when needed
- use headed dedicated Chromium for logins, visual debugging, screenshots, downloads, uploads, anti-bot weirdness, or human takeover
- use headless only for repeatable low-touch automation where visual debugging and takeover are not needed

## Config Guardrails

- Keep `channels.slack.groupPolicy` set to `open`.
- Treat `~/.openclaw/secrets/` as the canonical home for secrets.
- Do not move or rewrite OpenClaw-managed credential files casually.
- Never modify `openclaw.json` without checking the config schema first.
- `openclaw doctor --fix` can clean invalid config keys.
- After `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale.
- If GPT-5.4 subagent sessions can inject provider blocks into config, verify provider keys after config work.

## Debugging Anchors

- If the gateway unloads, recover with `openclaw gateway install && openclaw gateway start`

## Local Reference Notes

- Sharing reports: do not send GitHub repo links. Create a Google Doc from markdown, grant access, then share the doc link.
- Before editing an existing Google Doc, read it with `gog docs cat` and `gog docs structure`. Insert into existing sections, not above them, then re-read.
- If the API rejects a `.docx`, do not silently convert it; ask how to proceed.
