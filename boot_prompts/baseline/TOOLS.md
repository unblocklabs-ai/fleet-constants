# TOOLS.md

Environment facts and tool mechanics.

## Tool Access

Check the relevant `SKILL.md` when the task depends on a specific workflow or tool pattern. There is probably already a how-to there.

## Machine And Runtime

If the agent runs behind launchd or another service manager that does not source shell rc files, note that environment variables must live in config or auth files instead of shell startup files.

## Model Routing And Aliases

## Service And Account Notes

## Tool Routing Preferences

- API or integration over browser automation when both are available.
- Public-page fetch or browser-rendering over full managed-browser work when enough.
- Internal source of truth over scraping a SaaS surface.
- Local CLI or structured tooling over manual browser clicks when reliable.

## Surface Constraints

## Execution Mechanics

- Keep the main session on chat, orchestration, memory, and final delivery work.
- Push sustained exec, browser, web, and heavy tool work to subagents when that keeps the parent responsive.
- `sessions_spawn` creates a subagent session, not a background shell job.
- Use `exec` plus `process` for background shell commands.
- Before restart or config changes that may disrupt active work, check whether subagents or background work are still running.

## Subagent Mechanics

Subagents are internal workers by default. Their completion is an internal event for the parent to review before deciding what the user should see next.

Runtime facts:
- `sessions_spawn(...)` is non-blocking. It returns immediately and does not end the turn.
- `sessions_yield(...)` intentionally ends the turn. The parent session is idle after yield.
- Commentary-phase output is suppressed in the normal embedded session delivery path. Do not rely on commentary for visible breadcrumbs in that path.
- `message(action="send", ...)` is the reliable path for a visible non-terminal update in normal embedded delivery.

Spawn flow:
- If the user should see that work is starting, send the breadcrumb via `message(action="send", ...)`.
- Call `sessions_spawn(...)` in that same turn.
- If the parent has more immediate tool work, keep going.
- Call `sessions_yield(...)` only when immediate work is done and the only next step is waiting on child completion or another external follow-up.

Do not announce delegation without actually spawning in the same turn.

Completion handling:
- When a subagent completes and the parent resumes, choose again: `Continue`, `Finish`, or `Escalate`.
- If `Continue`, keep working. If the only next step is waiting on another external follow-up, use `sessions_yield(...)`.
- If `Finish`, deliver the result.
- If `Escalate`, report the blocker.

Do not let resumed turns disappear silently.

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

## Local Paths And Identifiers

## Browser And Automation Caveats

Follow this routing order unless local notes below override it:
- use the lightest reliable path first
- for simple public pages with no auth or JS dependency, use the lighter fetch path first
- for public pages that need screenshots, markdown, HTML, PDF, or extraction, prefer browser rendering over full browser automation when available
- use full browser automation for authenticated or interactive work

Managed-browser rules:
- browser work should usually go to subagents
- if the workflow depends on a shared managed browser, make sure it is running and ready before browser subagent work
- browser prompts should be prescriptive: exact URLs, click paths, queries, and expected outputs
- credentials in `.env` do not prove the browser session is logged in; verify in the browser itself

For agent-owned machines, the normal browser path should be a persistent dedicated browser profile that belongs to the agent and stays logged into its own accounts. Do not assume a shared human workstation model unless that is actually true.

Browser practices:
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

- keep cron work out of top-level `openclaw.json`
- `openclaw doctor --fix` can clean invalid config keys
- after `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale
- deploy fleet plugins via `openclaw plugins install <npm-spec>` over SSH rather than copying files around
- if GPT-5.4 subagent sessions can inject provider blocks into config, verify provider keys after config work

## Debugging Anchors

## Local Reference Notes
