# TOOLS.md

Environment facts and tool mechanics. Reference this, do not free-remember it.

## Tool Access

OpenClaw injects the active tool surface. Skills provide workflows, playbooks, and routing guidance. Check the relevant `SKILL.md` when the task depends on a specific workflow or tool pattern.

## Machine And Runtime

Agent-specific local runtime facts go here.

Typical entries:
- host or machine name
- OS and shell
- primary workspace path
- OpenClaw version notes
- PATH caveats
- canonical secret or auth locations
- local sandbox or launchd quirks

If the agent runs behind launchd or another service manager that does not source shell rc files, note that environment variables must live in config or auth files instead of shell startup files.

## Model Routing And Aliases

Agent-specific model aliases and routing notes go here.

Typical entries:
- which aliases actually exist on this agent
- preferred model for main-thread work
- preferred model for subagents
- heavier reasoning model
- browser-heavy or structured-work model preferences

## Service And Account Notes

Organize this by service, not as one giant blob.

Typical entries:
- account names
- workspace IDs
- store slugs
- company IDs
- base URLs
- auth file paths
- environment-specific access notes

## Tool Routing Preferences

This section should hold the preferred route when multiple tool paths exist for the same job.

Examples:
- Prefer an API or integration over browser automation when both are available.
- Prefer a public-page fetch or browser-rendering path over full managed-browser work when that is enough.
- Prefer an internal source of truth over scraping a SaaS surface.
- Prefer local CLI or structured tooling over manual browser clicks when the route is reliable.

Populate this with the actual local preferences for the agent. Keep it opinionated and practical.

## Surface Constraints

Technical requirements per channel. Voice and tone guidance lives in `SOUL.md`.

Typical entries:
- Slack threading requirements, rich-text support, and Block Kit constraints.
- iMessage or SMS plain-text limitations, length ceilings, and formatting caveats.
- Email formatting, attachment handling, and delivery quirks.

Only keep tool and API realities here. If a note is about tone, brevity, or social judgment, it belongs in `SOUL.md`.

## Execution Mechanics

This section should capture tool-execution mechanics that are true in the local environment.

Typical entries:
- Which operations are safe to parallelize and which must stay sequential.
- Known timeout defaults or hard ceilings for browser, shell, or gateway work.
- File-write behavior, atomicity expectations, or retry caveats.
- Idempotency notes for local scripts and commands.

Keep this mechanical. If a note is really about ownership or autonomy, move it to `AGENTS.md`.

## Subagent Mechanics

Subagents are internal workers by default. Treat their completion as an internal update for the parent agent to review before deciding what the user should see next.

For user-facing work that will spawn and yield, the normal shape is two messages, not one blended update:
- first, a short visible start message so the user sees that work began
- then spawn and yield
- later, the clean finish or blocker message when the child completes

Do not bundle the start breadcrumb and the post-spawn status into one assistant turn. Avoid shapes like "Yep, I'm sending one... Sent. It's doing X." The start message should stand on its own, then the session should yield.

When a spawned subagent's result is needed before the next decision, call `sessions_yield` after spawning so the parent can resume on completion.

Completion announces should normally wake and resume the parent session instead of producing a second user-facing message. If the requester session is not actively resumable, external delivery may still be required so the completion does not disappear.

When a user-facing parent session resumes after a subagent completion, it must resolve visibly one way or another: send a normal reply, use a user-visible messaging tool, or explicitly call `sessions_yield` again. Do not let resumed completion turns disappear silently.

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

File paths, formats, and loading constraints.

Typical entries:
- Daily note location.
- Root `MEMORY.md` location.
- Whether daily notes are append-only.
- Whether long-term memory is curated or raw.
- Any environment-specific privacy or context constraints around loading memory files.

If a note is really a retrieval philosophy, put it in `AGENTS.md`. If it is about where files live or when they are safe to load in this environment, it belongs here.

## Local Paths And Identifiers

Canonical local paths, aliases, and durable identifiers go here.

Typical entries:
- Home and workspace paths.
- Secrets or auth-file locations.
- Log directories.
- Service hostnames, ports, or store slugs.
- Model aliases that actually exist on this agent.
- Canonical account IDs or workspace IDs.

## Browser And Automation Caveats

The local browser reality goes here.

Typical entries:
- Startup requirements.
- Profile names.
- Headless versus headed constraints.
- Auth or saved-session caveats.
- Download paths.
- Upload behavior.
- Anti-bot or timing quirks.

If browser work has a known local routing order, capture it here.

Useful generic routing order:
- use the lightest reliable path first
- for simple public pages with no auth or JS dependency, use the lighter fetch path first
- for public pages that need screenshots, markdown, HTML, PDF, or extraction, prefer browser rendering over full browser automation when available
- use full browser automation for authenticated or interactive work

Useful managed-browser rules:
- browser work should usually go to subagents
- if the workflow depends on a shared managed browser, make sure it is running and ready before browser subagent work
- browser prompts should be prescriptive: exact URLs, click paths, queries, and expected outputs
- credentials in `.env` do not prove the browser session is logged in; verify in the browser itself

For agent-owned machines, the normal browser path should be a persistent dedicated browser profile that belongs to the agent and stays logged into its own accounts over time. Do not assume a shared human workstation model unless that is actually true.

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

Local hazards around config, gateway behavior, plugin updates, cron storage, secrets, or launch agents.

Good entries are concrete:
- where cron jobs actually live
- which config file is canonical
- which validation step must happen before writing config
- which deployment path is safe versus unsafe
- which mistake has caused restart loops before

Common fleet-wide guardrails:
- keep cron work out of top-level `openclaw.json`
- `openclaw doctor --fix` can clean invalid config keys
- after `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale
- deploy fleet plugins via `openclaw plugins install <npm-spec>` over SSH rather than copying files around
- if GPT-5.4 subagent sessions can inject provider blocks into config, verify provider keys after config work

## Debugging Anchors

The shortest useful answers to "where do I look first when this breaks."

Typical entries:
- main error log path
- first diagnostic command for gateway failures
- canonical place to inspect browser state
- normal location of service-specific logs
- path to maintenance notes or health reports

Keep this terse and operational.

## Local Reference Notes

Overflow for compact local notes that do not fit the sections above. Use sparingly. If it turns into a junk drawer, split it into a real section or move it out of `TOOLS.md`.
