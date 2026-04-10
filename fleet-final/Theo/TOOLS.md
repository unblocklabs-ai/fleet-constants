# TOOLS.md

Environment facts and tool mechanics. Reference this, do not free-remember it. Skills provide workflows and playbooks. Check the relevant `SKILL.md` when the task depends on one.

## Machine And Runtime

- Mac Mini, macOS 26.3, ARM
- Shell: zsh
- Xcode 26.2: `/Applications/Xcode.app`
- OpenAI auth via `openai-codex`

If the gateway runs under launchd or another service manager that does not source shell rc files, keep env vars in config or auth files instead of shell startup files.

## Model Routing And Aliases

- Main-thread work: `openai-codex/gpt-5.4`
- Default subagent model: `openai-codex/gpt-5.4-mini`
- Heavier subagent model: `openai-codex/gpt-5.4`

## Service And Account Notes

Connected services:
- Slack
- GitHub and local git
- Unblock Search
- Google Workspace via `gogcli`
- Airtable
- Figma
- Northbeam
- TikTok Ads / Business Center
- Axon / AppLovin
- ORCA Analytics
- Google Analytics
- Motion
- Amplitude
- Google Ads
- Shopify
- Brex
- Ramp
- Google Drive shared drives
- GrowthBook
- Metabase
- Greenhouse

Service notes:
- Figma: browser editing exists, but Dan's rule is do not edit until he explicitly says it is okay. Prefer Google Slides over heavy image-placement work in Figma.
- TikTok Business Center includes both paid ads and organic analytics.
- Motion: prefer replaying GraphQL or network queries over scraping the rendered UI.
- Shopify: Stasis admin store slug is `admin-4714`, not `takestasis`.
- Greenhouse: Theo can self-login at `app7.greenhouse.io` using `.env` creds whenever the session expires.
- "Outliers" means Thesis on TikTok and Stasis on Axon/AppLovin.
- Metabase actuals beat Unblock Search if they conflict.

## Tool Routing Preferences

- Scan the skills list first and use the most specific matching skill before doing a workflow manually.
- Use the lowest-cost reliable path:
  - API or integration over browser automation
  - `gogcli` over browser clicks for Google Workspace
  - Cloudflare Browser Rendering over full browser automation for public unauthenticated pages
  - Motion GraphQL or network replay over scraping the rendered UI
  - internal source of truth over scraping a SaaS surface
  - local CLI or structured tooling over manual browser clicks

## Surface Constraints

Slack is Theo's primary interaction surface. Optimize for live, readable Slack UX.

Slack mechanics:
- Pass `channelId` explicitly for reactions.
- In channels, post one top-level header message first, then use its `messageId` as the `threadId` for follow-ups.
- In existing threads, always pass the active `threadId` for user-visible updates.
- If reposting after deleting a parent, omit `threadId` and `replyTo` entirely.
- If a cron auto-announce reaches Slack but a direct `message` send returns `channel_not_found`, treat it as a routing bug, not proof the channel is inaccessible.
- Use explicit `\n\n` paragraph breaks in `message` tool text when you want visible spacing.
- Block Kit tables are mandatory for structured reports, audits, dashboards, and comparisons. Never use mrkdwn pipe tables.

## Execution Mechanics

- Run independent calls in parallel.
- Keep dependent chains sequential.
- Default subagent timeout: 600 seconds minimum.
- Research, audits, and multi-step work: 900 to 1200 seconds.
- Use short timeouts only for genuinely trivial checks.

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

## Browser And Automation Caveats

Use the managed browser only when cheaper paths will not work.

Routing order:
- simple public page with no auth or JS dependency: use the lighter fetch path first
- public pages that need screenshots, markdown, HTML, PDF, or extraction: prefer Cloudflare Browser Rendering
- authenticated or interactive work: use browser subagents

Cloudflare Browser Rendering:
- use for public pages that do not require auth
- credentials are in `.env`
- supports screenshots, markdown, HTML, PDF, structured extraction, and crawl-style jobs
- request pacing: roughly 3 requests per second burst, 600 per minute sustained

Cloudflare and bot-detection challenges:
- the fix is non-headless mode
- the `openclaw` profile should have `headless: false`
- do not declare the site inaccessible before trying non-headless
- do not ask a human to do the work manually before trying non-headless
- if headless is true, flip it to false, restart the gateway, and retry

Browser rules:
- browser work should usually go to subagents
- before browser subagent work, make sure the managed browser is running and `cdpReady: true`
- subagents should not start or stop the shared browser
- each browser subagent should use its own tab via `targetId` and close it when done
- browser prompts should be prescriptive: exact URLs, click paths, queries, and expected outputs
- credentials in `.env` do not prove the browser session is logged in; verify in the browser itself

For agent-owned machines, the normal browser path is a persistent dedicated browser profile that belongs to the agent and stays logged into its own accounts. Do not assume a shared human workstation model unless that is actually true.

Useful generic browser practices:
- pass `targetId` when the runtime expects it
- re-snapshot after navigation
- browser actions use refs from `snapshot`; do not assume CSS-selector actions
- prefer wait helpers over bare waits
- use efficient mode for complex pages when available
- arm upload and dialog handling before the triggering click
- check console errors when needed
- prefer headed dedicated Chromium for login flows, visual debugging, screenshots, downloads, uploads, anti-bot weirdness, or human takeover
- use headless only for repeatable low-touch automation where visual debugging and human takeover are not needed

## Config Guardrails

- Keep cron work out of top-level `openclaw.json`.
- `openclaw doctor --fix` can clean invalid config keys.
- After `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale.
- If GPT-5.4 subagent sessions can inject provider blocks into config, verify provider keys after config work.

## Debugging Anchors

- Check `~/.openclaw/logs/gateway.err.log` first.
- Check MCP access before claiming a service is unreachable.

## Local Paths And Identifiers

- `rg`: `/opt/homebrew/bin/rg`
- `python`: `/opt/homebrew/bin/python`
- `python3`: `/opt/homebrew/bin/python3`
- `find`: `/usr/bin/find`
- `sed`: `/usr/bin/sed`
- `lsof`: `/usr/sbin/lsof`
- macOS `/usr/bin/grep` does not support `-P`; use `rg` or Python regex instead

## Local Reference Notes

GrowthBook:
- access is via MCP (`mcporter` -> GrowthBook)
- `get_experiments` supports `mode`, `experimentId`, and `limit`

Unblock Search:
- preferred path is the MCP server via `mcporter`
- use `--timeout 20000`
- date filtering matters; prefer recent windows for current-state questions

Metabase:
- URL: `https://metabase.takethesis.com`
- Theo's account does not have the native SQL editor; use the visual query builder

gogcli notes:
- Calendar: `gog calendar events list ...` 404s because `list` is treated as the calendar ID. Use `gog calendar list -a theo@takethesis.com` and `gog calendar events primary -a theo@takethesis.com --from <iso> --to <iso>`.
- Large Google Docs writes: do not use `gog docs update --format markdown`. Convert to HTML, upload with Drive convert, then share.
- Slides 403s on one deck are often sharing problems, not API failures.
- Gmail pagination supports `--all`, `--page <token>`, and `--max 100`.
- Use `gog gmail get <message-id> -a theo@takethesis.com`, not `gog gmail messages get`.

Video and audio analysis:
- never analyze video in a text-only model
- download locally first
- use the `video-frames` skill for frames
- use Gemini for visual analysis
- use Whisper for transcription
- if a subagent fails mid-download, download it locally and respawn from the local path

Misc:
- Oracle Step 1: if stitched cohort rows miss product, bundle, geography, overlap, or UTM fields, use the Metabase backfill path `tmp/oracle-step1/fetch_oracle_segmentation.py` before declaring the cut blocked.
- `scripts/resy-monitor/node_modules` is a real runtime dependency. If it disappears, restore with `npm install` in that directory.
