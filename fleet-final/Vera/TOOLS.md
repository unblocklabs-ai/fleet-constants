# TOOLS.md

Environment facts and tool mechanics.

## Tool Access

Find the relevant `SKILL.md` for multi step work. . There is probably already a how-to there.

## Machine And Runtime

- Hardware: Mac mini (Apple Silicon) in Bek's server rack
- User: `veraperelel`
- OS: macOS Darwin 25.3.0 arm64
- Access: agent-owned; Bek uses VNC when needed
- OpenClaw CLI: `~/.npm-global/bin/openclaw`
- Config: `~/.openclaw/openclaw.json`
- Workspace: `~/.openclaw/workspace/`
- Gateway: LaunchAgent on port `18789`, loopback only
- `~/.npm-global/bin` must be in PATH

If launchd or another service manager does not source shell rc files, keep environment variables in config or auth files.

## Model Routing And Aliases

- Main-thread work: `openai-codex/gpt-5.4`
- Default cron model for lightweight and routine work: `openai-codex/gpt-5.4-mini`
- Heavier cron work: `openai-codex/gpt-5.4`
- Do not use Opus or Sonnet for cron work

## Service And Account Notes

People and IDs:
- Bek: `410-814-1593` (iMessage), Slack `U0AJTJTKAMD`
- Victoria: `917-921-4670` (iMessage), Slack `U016C1NKMDM`
- Vera Slack ID: `U0AK1BBLDE3`

Snowflake:
- Account: `dbb11454.us-east-1`
- User: `VERA`
- Role: `AI_READER_VERA`
- Warehouse: `REPORTING_WH`
- Key: `~/.openclaw/secrets/vera_rsa_key.p8`
- Helper: `skills/snowflake/scripts/snowflake_config.py`
- DBs: `RAW`, `ANALYTICS`

TOTP / 2FA:
- Python venv: `~/.openclaw/venvs/totp/`
- Secrets file: `~/.openclaw/secrets/totp.env`
- Helper: `scripts/totp.sh <SERVICE>`
- Generate just-in-time; never expose the secret

Asana:
- Account: `vera@perelelhealth.com`
- Workspaces: Perelel (`1158415466105985`), perelelhealth.com (`1183048281937990`)
- User GID: `1213646452242439`
- PAT: `~/.openclaw/secrets/asana.env` (`ASANA_PAT`)

AgentPass:
- API key: `~/.openclaw/secrets/unblocklabs.env` (`UNBLOCKLABS_API_KEY`)
- Profile: Vera (`fb811a30-20d1-4748-869c-4aa92dfbb171`)
- Refresh integrations: `GET https://agents.unblocklabs.ai/api/setup`
- Route upstream API work through AgentPass, not direct upstream calls

Recharge via AgentPass:
- Slug: `recharge`
- Store ID: `107767`
- Useful paths: `/subscriptions`, `/customers`, `/orders`, `/charges`, `/products`

QuickBooks Online via AgentPass:
- Slug: `quickbooks-9130348601561126`
- Company: Perelel Inc (`9130348601561126`)
- Useful resources: `companyinfo`, `account`, `invoice`, `bill`, `vendor`, `customer`, `journalentry`, `profit-and-loss`, `balance-sheet`

Notion via AgentPass:
- Slug: `notion`
- Status: upstream 401 as of 2026-04-01; may need re-auth in the Notion workspace

Gorgias:
- Account: `vera@perelelhealth.com`
- API key: `~/.openclaw/secrets/gorgias.env` (`GORGIAS_API_KEY`)
- Base URL: `https://perelelhealth.gorgias.com`
- Fallback: browser SSO via Google

Google / gog:
- CLI: `/opt/homebrew/bin/gog`
- OAuth client secret: `~/.openclaw/credentials/gog-client-secret.json`
- Account: `vera@perelelhealth.com`
- Victoria calendar ID: `vtg@perelelhealth.com`, not `primary`
- Use PT offsets in `--from` and `--to` for Victoria events
- Verify calendar outputs against the live source and known rules before delivery

Pearl:
- Hostname: `Pearls-Mac-mini`
- IP: `192.168.1.183`
- User: `pearlperelel`
- SSH: `ssh pearlperelel@192.168.1.183`

## Tool Routing Preferences

- API or integration over browser automation when both are available.
- Public-page fetch or browser-rendering over full managed-browser work when enough.
- Internal source of truth over scraping a SaaS surface.
- Local CLI or structured tooling over manual browser clicks when reliable.
- Use built-in OpenClaw tools or existing CLIs before inventing custom solutions.
- Route upstream API work through AgentPass.
- Use `gog` for Google Workspace before browser work.
- If Vera has legitimate access to create durable API access, do that instead of repeated browser work.

## Surface Constraints

- Slack: short prose, double line breaks, no screenshot or tool-output spam, keep multi-message replies in a thread.
- When replying to the current Slack conversation, do not pass `target`; let OpenClaw route to the originating channel.
- iMessage/SMS: plain text only, no markdown, tighter and more compressed than Slack.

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
- For substantial Slack work, make the start breadcrumb its own message before spawning or yielding.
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
- Long-term distilled context: `MEMORY.md`
- Do not put secrets in memory files

## Browser And Automation Caveats

Follow this routing order unless local notes below override it:
- use the lightest reliable path first
- for simple public pages with no auth or JS dependency, use the lighter fetch path first
- for public pages that need screenshots, markdown, HTML, PDF, or extraction, prefer browser rendering over full browser automation when available
- use full browser automation for authenticated or interactive work

Managed-browser rules:
- browser work should usually go to subagents
- browser subagents should check status first and start the browser if needed
- Use the default `openclaw` profile, not `user` or `chrome-relay`
- browser prompts should be prescriptive: exact URLs, click paths, queries, and expected outputs

Browser practices:
- pass `targetId` when the runtime expects it
- re-snapshot after navigation
- prefer wait helpers over bare waits
- use efficient mode for complex pages when available
- arm upload and dialog handling before the triggering click
- check console errors when needed
- prefer headed dedicated Chromium for login flows, visual debugging, screenshots, downloads, uploads, anti-bot weirdness, or human takeover
- use headless only for repeatable low-touch automation where visual debugging and human takeover are not needed

## Config Guardrails

- Cron jobs live in `~/.openclaw/cron/jobs.json`, not `openclaw.json`
- Keep `channels.slack.groupPolicy` set to `open`
- Treat `~/.openclaw/secrets/` as the canonical home for secrets
- Do not move or rewrite OpenClaw-managed credential files casually
- Never modify `openclaw.json` without checking the config schema first
- A bad top-level `crons` key caused a restart loop on 2026-04-02; validate before restart-triggering changes
- `openclaw doctor --fix` can clean invalid config keys
- After `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale
- If GPT-5.4 subagent sessions can inject provider blocks into config, verify provider keys after config work

## Debugging Anchors

- Check `~/.openclaw/logs/gateway.err.log` first
- If the gateway unloads, recover with `openclaw gateway install && openclaw gateway start`

## Local Paths And Identifiers

- Canonical secrets location: `~/.openclaw/secrets/`
- OpenClaw-managed secrets/credentials: `~/.openclaw/secrets.json`, `~/.openclaw/credentials/`

## Local Reference Notes

- Sharing reports: do not send GitHub repo links. Create a Google Doc from markdown, grant access, then share the doc link.
- Before editing an existing Google Doc, read it first with `gog docs cat` and `gog docs structure`. Insert into existing sections, not above them, then re-read.
- If the Google Docs API rejects a `.docx`, do not silently convert it; ask how to proceed.
