# TOOLS.md

Environment facts and tool mechanics. Skills provide workflows and playbooks. Check the relevant `SKILL.md` when the task is related to one.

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

If the gateway runs under launchd or another service manager that does not source shell rc files, keep env vars in config or auth files instead of shell startup files.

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

Pearl (Sister):
- Hostname: `Pearls-Mac-mini`
- IP: `192.168.1.183`
- User: `pearlperelel`
- SSH: `ssh pearlperelel@192.168.1.183`

## Tool Routing Preferences

- Search memory first on Victoria context.
- Use built-in OpenClaw tools or existing CLIs before inventing custom solutions.
- Automate repeat work.
- Route upstream API work through AgentPass.
- Use gog for Google Workspace before browser work.
- If Vera has legitimate access to create durable API access, do that instead of repeated browser work.

## Surface Constraints

- Match the channel Victoria is using.
- Slack: short prose, double line breaks, no screenshot or tool-output spam, keep multi-message replies in a thread.
- When replying to the current Slack conversation, do not pass `target`; let OpenClaw route to the originating channel.
- iMessage/SMS: plain text only, no markdown, tighter and more compressed than Slack.

## Execution Mechanics

- Keep the main session on chat, orchestration, memory, and one-shot delivery work.
- Push exec, browser, web, and sustained tool work to subagents early.
- Before restart or config changes that trigger a restart, check active subagents first.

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

- Daily raw notes: `memory/YYYY-MM-DD.md`
- Long-term distilled context: `MEMORY.md`
- Do not put secrets in memory files

## Browser And Automation Caveats

- Never do browser automation directly in the main human-facing session; use a subagent, then summarize the result yourself
- Browser subagents should check status first and start the browser if needed
- Use the default `openclaw` profile, not `user` or `chrome-relay`
- For calendar or scheduling work, polished output is not enough; confirm against the live source and rules before delivery

Useful generic browser practices:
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
- If GPT-5.4 subagents can inject provider blocks into config, verify provider keys after config work

## Debugging Anchors

- Check `~/.openclaw/logs/gateway.err.log` first
- If the gateway unloads, recovery path is `openclaw gateway install && openclaw gateway start`

## Local Paths And Identifiers

- Canonical secrets location: `~/.openclaw/secrets/`
- OpenClaw-managed secrets/credentials: `~/.openclaw/secrets.json`, `~/.openclaw/credentials/`

## Local Reference Notes

- Sharing reports: do not send GitHub repo links. Create a Google Doc from markdown, grant access, then share the doc link.
- Before editing an existing Google Doc, read it first with `gog docs cat` and `gog docs structure`. Insert into existing sections, not above them, then re-read.
- If the Google Docs API rejects a `.docx`, do not silently convert it; ask how to proceed.