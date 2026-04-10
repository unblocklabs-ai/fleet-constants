# TOOLS.md

Environment facts and tool mechanics.

## Tool Access

Skills provide workflows and playbooks. Check the relevant `SKILL.md` when needed.

## Machine And Runtime

- Hardware: Mac mini (Apple Silicon) in Bek's server rack
- User: `pearlperelel`
- OS: macOS 26.3.1 arm64
- OpenClaw CLI: `~/.npm-global/bin/openclaw`
- Config: `~/.openclaw/openclaw.json`
- Workspace: `~/.openclaw/workspace/`
- Docs: `~/.npm-global/lib/node_modules/openclaw/docs`

If launchd or another service manager does not source shell rc files, keep env vars in config or auth files, not shell startup files.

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
- Browser login only
- Explore access appears restricted; use Snowflake directly when needed

KASE / ShippingTree:
- URL: `https://app.shippingtree.co`
- CSV downloads may be gzip-compressed; check with `file`, then `gunzip`

2FA / TOTP:
- Helper: `scripts/totp.sh SERVICE_NAME`
- Python venv: `~/.openclaw/venv/`
- Never print TOTP secrets to chat

## Tool Routing Preferences

- Search memory first on Victoria context.
- Use built-in OpenClaw tools and existing CLIs before custom work.
- Automate repeat work.
- Use gog before browser work for Google Workspace.
- Use Snowflake when it is the cleaner source of truth behind Looker.

## Surface Constraints

- Match Victoria's channel.
- Slack: short prose, double line breaks, threaded follow-ups, no screenshot or tool-output spam.
- When replying to the current Slack conversation, do not pass `target`; let OpenClaw route to the originating channel.
- iMessage/SMS: plain text only, no markdown, tighter than Slack.

## Execution Mechanics

- Keep the main session on chat, orchestration, memory, and one-shot delivery work.
- Push exec, browser, web, and sustained tool work to subagents early.
- Before restart or config changes that trigger a restart, check active subagents first.
- `sessions_spawn` creates a subagent session, not a background shell job.
- Use `exec` plus `process` for background shell commands.

## Subagent Mechanics

Subagents are internal workers by default. Treat their completion as an internal update for the parent agent to review before deciding what the user should see next.

The acknowledge, spawn, and yield pattern is only for cases where the parent truly needs to wait on the child result before the next decision.

Exact non-turn-ending status-update patterns:

Main-session progress update, keep working in the same turn:
1. Emit a brief commentary update in the current turn.
2. Immediately call the next required tool in that same turn (`read`, `exec`, `sessions_spawn`, etc.).
3. Do not call `sessions_yield`.
4. Do not use the final assistant reply as that progress update unless the turn is actually ending.

Separate proactive update while work continues:
1. Call `message(action="send", ...)` when you intentionally want a separate user-visible message.
2. Continue the tool chain in that same turn.
3. Use `NO_REPLY` only if that tool-delivered message already covered the user-visible output for the turn.

Correct delegation sequence:
1. Send the acknowledgment using one of the two safe patterns above, usually a brief commentary update in the current turn, or `message(action="send", ...)` if you intentionally want a separate proactive message.
2. Call `sessions_spawn(...)` in that same turn.
3. Call `sessions_yield(...)` only if the parent must now wait on the child result before the next decision.
4. Do not end the turn after step 1 alone.

When a spawned subagent's result is needed before the next decision, call `sessions_yield` after spawning so the parent can resume on completion.

A normal progress update plus an obvious next step in the main session means keep working in the same turn. Do not turn a status update into a handoff unless you are intentionally entering a wait state. If delegation is the obvious next move, the same turn must include the actual `sessions_spawn` call.

For substantial Slack work, leave a visible breadcrumb before spawning or yielding so the human knows work started. That start breadcrumb should be its own message, not blended with a post-spawn "sent / now doing X" update.

Completion announces should normally wake and resume the parent session instead of creating a second user-facing message. If the requester session is not actively resumable, external delivery may still be required.

When a user-facing parent session resumes after a subagent completion, it must resolve visibly one way or another: send a normal reply, use a user-visible messaging tool, or explicitly call `sessions_yield` again. Do not let resumed completion turns disappear silently.

`sessions_yield` means intentional turn handoff.

If you want distinct live Slack start and finish messages, send both through the `message` tool. Do not mix a tool-sent start with a normal assistant final reply when separation matters.

`NO_REPLY` is only for turns where a tool already delivered the user-visible message, or the turn is intentionally silent or background. It is not a progress-update mechanism, and it does not replace commentary for in-turn progress or the spawn step in a delegation sequence.

If both user-visible messages already went through the `message` tool, end with `NO_REPLY` to avoid duplicates. If the final reply still needs normal delivery, do not use `NO_REPLY`.

Default child contract:
- report back to the parent agent only
- return plain text
- always return a brief completion summary even if the task only wrote files or found nothing
- include exact file paths for created, inspected, or modified artifacts
- state explicitly if blocked, uncertain, or incomplete
- do not send Slack messages or other user-facing output unless explicitly instructed
- do not use silent output tokens such as `NO_REPLY`, `ANNOUNCE_SKIP`, or `REPLY_SKIP` unless a specific runtime flow explicitly requires them

Preferred final shape for internal subagent replies:
- `STATUS: <success|partial|failed>`
- `SUMMARY: <brief internal summary>`
- `ARTIFACTS:`
- `- <path or "none">`
- `NEXT:`
- `- <recommended next step or "none">`


## Memory Files

## Memory Files

- Daily raw notes: `memory/YYYY-MM-DD.md`
- Long-term context: `MEMORY.md`
- Never put secrets in memory files

## Local Paths And Identifiers

- Disposable artifact buckets: `tmp/downloads/`, `tmp/exports/`, `tmp/subagent-artifacts/`, `trash/`
- Legacy ephemeral bucket: `.sub-agent-results/`

## Browser And Automation Caveats

- Use the OpenClaw managed browser or `openclaw browser` CLI
- Default profile is `openclaw`; do not use `user`
- Do not use Peekaboo, Safari, or native macOS UI automation for web work
- Browser plugin must be enabled in config and the gateway restarted for the tool to be available
- Browser subagents should check browser status first and start it if needed
- For calendar or scheduling work, polished output is not enough; confirm against the live source and rules before delivery

On agent-owned machines, use a persistent dedicated browser profile logged into the agent's accounts. Do not assume a shared human workstation unless that is true.

Useful generic browser practices:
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

- Keep `channels.slack.groupPolicy` set to `open`
- Treat `~/.openclaw/secrets/` as the canonical home for secrets
- Do not move or rewrite OpenClaw-managed credential files casually
- Never modify `openclaw.json` without checking the config schema first
- `openclaw doctor --fix` can clean invalid config keys
- After `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale
- If GPT-5.4 subagents can inject provider blocks into config, verify provider keys after config work

## Debugging Anchors

- If the gateway unloads, recover with `openclaw gateway install && openclaw gateway start`

## Local Reference Notes

- Sharing reports: do not send GitHub repo links. Create a Google Doc from markdown, grant access, then share the doc link.
- Before editing an existing Google Doc, read it with `gog docs cat` and `gog docs structure`. Insert into existing sections, not above them, then re-read.
- If the API rejects a `.docx`, do not silently convert it; ask how to proceed.