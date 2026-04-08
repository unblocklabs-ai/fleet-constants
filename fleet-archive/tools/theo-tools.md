# TOOLS.md - Local Notes

Use this file for setup-specific notes. Skills define the full workflows.

## Skill-First Rule
Before doing a task manually, scan the available skills list and use the most specific matching skill.

## Environment
- Mac Mini, macOS 26.3, ARM
- Shell: zsh
- Xcode 26.2 at `/Applications/Xcode.app`

## Model Preferences
- **Primary conversation model:** `openai-codex/gpt-5.4`
- **Fallback:** `openai-codex/gpt-5.4-mini`
- **Default subagent model:** `openai-codex/gpt-5.4-mini`
- **Heavier subagent model:** `openai-codex/gpt-5.4`
- **Legacy allowed but not preferred:** `openai-codex/gpt-5.2`
- **OpenAI auth:** Codex Pro OAuth via `openai-codex`
- **Anthropic:** no longer available via auth profile; removed as primary
- **Prompting note for GPT-5.4:** Prefer stronger execution scaffolding over higher reasoning effort. Be explicit about output contracts, tool persistence, dependency checks, completeness, verification, and phase before turning reasoning up.

## Captain's Log
- Runs from `skills/captains-log/`
- Scheduled as an OpenClaw cron every 3 hours
- Current cron model: `openai-codex/gpt-5.4`
- Precheck script: `scripts/precheck.sh`
- Writes summaries to `memory/YYYY-MM-DD.md`
- Old standalone Python implementation remains in `captains-log/`, but launchd is disabled

## Cloudflare Browser Rendering
Use for public pages that do not require auth.
- Account credentials are in `.env`
- Supports screenshots, markdown, HTML, PDF, structured extraction, and crawl-style jobs
- Skill folder: `skills/cloudflare-browser/`
- Request pacing: roughly 3 requests/sec burst, 600/min sustained
- Prefer this before browser automation for public pages

## Connected Services
Currently noted as available in this workspace:
- Slack, GitHub, Git, Unblock Search
- Google Workspace via `gogcli` (Gmail, Calendar, Drive, Docs, Sheets, Slides)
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

### Service Notes Worth Remembering
- **Figma:** Browser editing exists, but Dan's rule is do not edit until he explicitly says it is okay. Prefer Google Slides over heavy image-placement work in Figma.
- **TikTok Business Center:** Includes both paid ads and organic analytics.
- **Motion:** Prefer replaying GraphQL/network queries over scraping the rendered UI.
- **Shopify:** Stasis admin store slug is `admin-4714`, not `takestasis`.
- **Greenhouse:** Theo can self-login at `app7.greenhouse.io` using `.env` creds whenever the session expires. No approval needed (Bek directive, 2026-04-01).
- **Outliers naming:** On TikTok it means Thesis; on Axon/AppLovin it means Stasis.

## Browser Notes
Use the managed browser only when lower-cost options will not work.

### Routing Order
1. `web_fetch` for a simple page with no auth and no JS dependency
2. Cloudflare browser skill/scripts for public pages, screenshots, markdown, and extraction
3. Browser subagents for authenticated or interactive work

### Cloudflare / Bot Detection Challenges (NON-NEGOTIABLE)
When a site blocks the browser with a Cloudflare verification challenge or similar bot detection:
- **The fix is non-headless mode.** The `openclaw` profile must have `headless: false` in `~/.openclaw/openclaw.json`.
- **Do NOT declare the site inaccessible.** Switch to non-headless and retry.
- **Do NOT ask a human to do the work manually** before trying non-headless.
- The dedicated Chromium browser with non-headless mode passes virtually all Cloudflare challenges.
- If headless is currently true, flip it to false, restart the gateway, and retry.

### Browser Rules
- Browser work should go to subagents
- For the managed `openclaw` browser, start it with the documented CLI path first: `openclaw browser --browser-profile openclaw start`. Do not assume the tool wrapper will successfully launch/attach the browser from a cold state.
- After CLI startup, verify with `browser status` and confirm `running: true` and `cdpReady: true` before proceeding.
- Check `cdpReady` before spawning browser work
- Subagents should not call `browser start` or `browser stop`
- Each browser subagent should use its own tab via `targetId` and close it when done
- Prompts should be prescriptive: exact URLs, click paths, queries, and expected outputs
- Use longer timeouts for complex jobs instead of forcing a short cap
- Credentials in `.env` do not prove the browser session is logged in; verify in the browser itself

### Browser Profiles
- `openclaw`: default autonomous profile
- `user`: logged-in user browser, requires user involvement/approval

## Slack Notes
- Slack is the primary team interaction surface. Optimize for live, readable Slack UX.
- Prefer short prose and small paragraphs over dense blocks.
- Use double line breaks between distinct thoughts for readability.
- Avoid bullets unless structure clearly helps. Slack mrkdwn is not a reason to turn every answer into a list.
- For reactions, pass `channelId` explicitly from message metadata
- In channels, post one top-level header message first, then use its `messageId` as the `threadId` for follow-ups
- In existing threads, always pass the active `threadId` when using the `message` tool for user-visible updates
- If reposting after deleting a parent, omit `threadId` and `replyTo` entirely
- Do not write narration text between `message` tool calls; it can leak into Slack
- If a cron auto-announce reaches a Slack destination but a direct `message` send returns `channel_not_found`, treat it as a routing/target-resolution bug, not proof the channel is inaccessible.
- For substantial work, prefer two-message UX when helpful: a quick start acknowledgment, then a completion update.
- If you need distinct live Slack messages, send both user-visible messages via the `message` tool. Do not mix a tool-sent start message with a normal assistant final reply.
- Include explicit `\n\n` paragraph breaks in `message` tool text when you want visible spacing.
- If both user-visible messages were sent via the `message` tool, end with `NO_REPLY` to avoid duplicates.
- **Block Kit tables are mandatory** for any structured data (reports, audits, dashboards, comparisons). Use the `slack-block-kit` skill and post via Slack API. Never use mrkdwn pipe-tables.

## Subagent Timeouts
- Default `runTimeoutSeconds`: 600 (10 min) minimum
- Research/audit/multi-step tasks: 900–1200s
- LLMs have no concept of wall-clock time. Let them finish. Only use short timeouts for genuinely trivial single-command checks.

## Debugging Golden Rule
When something breaks, check `~/.openclaw/logs/gateway.err.log` first.

## GrowthBook
- API access via MCP (`mcporter` → GrowthBook)
- Can list experiments, get full details including results and metrics
- Use `get_experiments` tool: supports `mode` (metadata/summary/full), `experimentId`, `limit`
- Always check MCP access before claiming you can't reach a service

## Unblock Search
- Preferred path is the MCP server via `mcporter`
- Use `--timeout 20000`
- Date filtering matters; prefer recent windows when asking current-state questions
- If Unblock conflicts with Metabase actuals, Metabase wins

## Metabase
- URL: `https://metabase.takethesis.com`
- Theo's account does not have the native SQL editor; use the visual query builder

## Tasking Notes
- Linear is deprecated for Theo task management. Do not treat Linear limits as a blocker.
- Do not mention `USAGE_LIMIT_EXCEEDED` or other Linear write failures as the reason work cannot proceed when `tasks.db` is available. Just use `python3 scripts/task.py ...` and keep moving.
- `scripts/create-theo-task.sh` is legacy Linear glue. Do not use it for routine task capture.
- Use `python3 scripts/task.py ...` against `data/tasks.db` for all task creation, tracking, and stale-task audits.

## gogcli Notes
### Calendar
`gog calendar events list ...` returns a Google API 404 because it treats `list` as the calendar ID.
Use:
- `gog calendar list -a theo@takethesis.com`
- `gog calendar events primary -a theo@takethesis.com --from <iso> --to <iso>`

### Google Docs Writing
Do not use `gog docs update --format markdown` for large documents.
Use:
```bash
pandoc input.md -o /tmp/output.html
gog drive upload /tmp/output.html --name "Title" --convert -a theo@takethesis.com -j
gog drive share <docId> --email user@domain.com --role writer -a theo@takethesis.com
```
This avoids quota blowups from many small writes.

### Google Slides Access Errors
A `gog slides` 403 on one deck is often a sharing problem, not an API problem. Check deck access first.

### Gmail Pagination
Pagination is supported.
- Use `--all` for every page
- Use `--page <token>` for manual pagination
- Use `--max 100` to raise page size

### Gmail Message Retrieval
`gog gmail messages get ...` is invalid and throws an unexpected-argument error.
Use:
- `gog gmail get <message-id> -a theo@takethesis.com`
- `gog gmail list -a theo@takethesis.com --label INBOX --max 25`

## Shell Dependencies
Use absolute paths when needed because exec shells may not inherit a full PATH.
- `rg`: `/opt/homebrew/bin/rg`
- `python` / `python3`: `/opt/homebrew/bin/python`, `/opt/homebrew/bin/python3`
- `find`: `/usr/bin/find`
- `sed`: `/usr/bin/sed`
- `lsof`: `/usr/sbin/lsof`
- macOS `/usr/bin/grep` does not support `-P`; use `rg` or Python regex instead

## Video/Audio Analysis (NON-NEGOTIABLE)
Never analyze video in a text-only model.

### Routing Order for Video
1. Download the video locally (yt-dlp, curl, etc.)
2. Use the `video-frames` skill to extract frames
3. Send frames to **Gemini** for visual analysis
4. Use `openai-whisper` / `openai-whisper-api` for audio transcription
5. Combine Gemini visual analysis + Whisper transcript for full understanding

### What NOT to do
- Do NOT extract frames and feed them through the `image` tool in the main session
- Do NOT try to analyze video from a handful of screenshots in a text-only model
- Do NOT skip the Gemini step even if it means spawning an extra subagent

### If a subagent fails mid-download
Download the file yourself, then spawn a new subagent with the local path. The video-frames skill and Gemini analysis should always happen in a subagent, not in the main orchestrator session.

## Miscellaneous
- Kalshi market pages usually 429 under `web_fetch`; use the browser before declaring them unreachable
- Oracle Step 1 note: if the stitched cohort rows are missing product, bundle, geography, overlap, or UTM fields, that is not the end of the road. Use the Metabase backfill path (`tmp/oracle-step1/fetch_oracle_segmentation.py`) before saying the cut is blocked or unsupported.
- `scripts/resy-monitor/node_modules` is a real runtime dependency. If it disappears, restore with `npm install` in that directory. `run.sh` now self-heals this before checks.
- Maintenance patch notes live in `reference/maintenance-patches.md`
- Meta-learning index lives at `reference/meta-learning/BOOTSTRAP.md`
