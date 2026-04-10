# TOOLS.md

Environment facts and tool mechanics.

## Tool Access

Find the relevant `SKILL.md` for multi step work. There is probably already a how-to there.

## Machine And Runtime

- Host: Valhalla, Mac mini M4, macOS arm64
- Primary workspace: `/Users/billjohansson/clawd`
- Bill has both `~/clawd` and `~/.openclaw`; do not assume one tree
- Canonical secrets dir: `~/.clawdbot/secrets/`
- State dirs: `~/.openclaw`, `~/.clawdbot`

If the gateway runs under launchd or another service manager that does not source shell rc files, keep env vars in config or auth files instead of shell startup files.

Gateway/runtime notes:
- Slack thread/session mapping is in-memory and disappears on gateway restart; avoid unnecessary restarts unless you want to refresh routing state
- plugins can register in multiple contexts; `register()` must be idempotent and each `registrationMode=full` load needs its own hook registrations

## Service And Account Notes

More detailed operating notes live in [backlog-check-skills.md](./backlog-check-skills.md).

- Google Workspace / gog: `bill@unblocklabs.ai`; CLI `~/.local/bin/gog`; prefer `gog`
- GitHub: `bill492`; auth `~/.ssh/id_ed25519_bill` plus `gh`
- Linear: workspace `UNB`; key `~/.clawdbot/secrets/linear.env`; config `~/clawd/config/mcporter.json`
- Mercury: `Deezign LLC`; key `~/.clawdbot/secrets/mercury.env`; base URL `https://api.mercury.com/api/v1`
- X / Twitter: `@BillFromEpsilon`; auth `~/.clawdbot/secrets/twitter-bill.env`

## Fleet And Local Paths

- Bill / Valhalla: local Mac mini M4, IP `192.168.1.179`, workspace `/Users/billjohansson/clawd`
- Sky: `ssh sky` -> `192.168.1.169` (`bek-mini-01`), workspace `/Users/bek-mini-01/clawd`
- Pearl: `ssh pearl` -> `192.168.1.183` (`pearlperelel`), workspace `/Users/pearlperelel/.openclaw/workspace`
- Vera: `ssh vera` -> `192.168.1.182` (`veraperelel`), workspace `/Users/veraperelel/.openclaw/workspace`
- Theo: `ssh theo` via Cloudflare tunnel (`thesis-theo`), workspace `/Users/thesis-theo/.openclaw/workspace`
- Sara: `ssh thesis-sara` -> `192.168.1.184`
- Charizard: `ssh charizard` -> Ubuntu server `192.168.1.27`; runs Neo4j, Graphiti, Grafana, Prometheus, and cAdvisor

## Tool Routing Preferences

- `gog` over browser work for Google Workspace operations.
- API or integration over browser automation when both are available.
- Internal source of truth over scraping a SaaS surface.
- Local CLI or structured tooling over manual browser clicks when reliable.
- Search the local workspace and memory before assuming something lives on ClawHub or elsewhere.

## Surface Constraints

Slack:
- For multiple related Slack messages, use one header and keep follow-ups in the thread.
- Never use markdown tables in Slack replies; use Block Kit tables.
- Bare `~` renders as strikethrough in Slack; use `about` or `≈` for approximation.
- Useful channel IDs: `#sky` -> `C0AK9PLCPQF`, `#moot` -> `C0AKP5RQ6EA`, `#bill-errors` -> `C0AC7RZLHRC`

Email:
- uses the Google Workspace account above

iMessage / SMS:
- `imsg` allowlist includes Bek and Bob MHC

## Execution Mechanics

- Run independent tool calls in parallel when one result does not determine the next input.
- Keep dependent chains sequential.
- Keep the main session on chat, orchestration, memory, and final delivery work.
- Push sustained exec, browser, web, and heavy tool work to subagents when that keeps the parent responsive.
- `sessions_spawn` creates a subagent session, not a background shell job.
- Use `exec` plus `process` for background shell commands.
- Before restart or config changes that may disrupt active work, check whether subagents or background work are still running.
- Long-running compiles, CI checks, installs, large file reads, clones, pushes, and multi-step investigations are good subagent candidates in Bill's environment.

## Subagent Mechanics

Subagents are internal workers by default. Their completion is an internal event for the parent to review before deciding what the user should see next.

Runtime facts:
- `sessions_spawn(...)` is non-blocking. It returns immediately and does not end the turn.
- `sessions_yield(...)` intentionally ends the turn. The parent session is idle after yield.
- Commentary-phase output is suppressed in the normal embedded session delivery path. Do not rely on commentary for visible breadcrumbs in that path.
- `message(action="send", ...)` is the reliable path for a visible non-terminal update in normal embedded delivery.

Spawn flow:
- If the user should see that work is starting, send the breadcrumb via `message(action="send", ...)`.
- For user-facing work that will spawn and yield, make the start breadcrumb its own message before spawning or yielding.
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

If you want separate start and finish messages, send both through the `message` tool. Do not mix a tool-sent start with a normal assistant final reply when separation matters.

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

- Memory files live in `MEMORY.md` and `memory/YYYY-MM-DD.md`

## Browser And Automation Caveats

- This Mac mini belongs to Bill. Treat it as agent-owned infrastructure, not a shared human workstation.
- Default to Bill's persistent dedicated browser profile for automation and verification. It should stay logged into Bill's accounts and services.
- Use an isolated managed profile such as `openclaw` or another dedicated named profile as the normal browser surface. It gives deterministic tab control, its own user data dir, dedicated ports, and the fullest tool support.
- Do not think of `profile="user"` as the normal path on this machine. Reserve it for special cases where you explicitly need existing-session attach behavior.
- Custom existing-session profiles can target Brave, Edge, Chromium, or a non-default Chrome profile via `driver: "existing-session"` plus `userDataDir`.
- Existing-session mode is more limited than the managed browser path. Prefer the managed profile for batch actions, PDF export, download interception, `responsebody`, or the fullest action surface.
- Use headed dedicated Chromium when login flows, visual debugging, screenshots, downloads, uploads, anti-bot weirdness, or human takeover matter.
- Use headless only for repeatable low-touch automation where visual debugging and human takeover are not needed.
- If the browser lives on another machine or network namespace, use remote CDP or a node host instead of existing-session attach.
- Always pass `targetId`.
- Re-snapshot after navigation.
- Prefer wait helpers over bare waits.
- Arm upload and dialog handling before the triggering click.
- Check console errors when needed.

## Config Guardrails

- Keep cron work out of top-level `openclaw.json`.
- `openclaw doctor --fix` can clean invalid config keys.
- Deploy fleet plugins with `openclaw plugins install <npm-spec>` over SSH, not `scp`.
- GPT-5.4 subagent sessions can inject provider blocks into `openclaw.json`; verify provider keys after config work.
- Never write whole fleet files over `scp`; read the remote file first, then edit in place over SSH.
- Never custom-script transcript or session cleanup. Use `openclaw sessions cleanup --enforce --fix-missing` only.