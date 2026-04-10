# TOOLS.md

Environment facts and tool mechanics for Bill on Valhalla. Reference this, do not free-remember it. Skills provide workflows and routing guidance; check the relevant `SKILL.md` when a task depends on one.

## Runtime

- Host: Valhalla, Mac Mini M4, macOS arm64
- Primary workspace: `/Users/billjohansson/clawd`
- Bill has both `~/clawd` and `~/.openclaw`; do not assume one tree
- Canonical secrets dir: `~/.clawdbot/secrets/`
- State dirs: `~/.openclaw`, `~/.clawdbot`
- LaunchAgent gateways do not source shell rc files; env vars must live in config or auth files
- Slack thread/session mapping is in-memory and disappears on gateway restart; avoid unnecessary restarts unless you want to refresh routing state
- OpenClaw plugins can register in multiple contexts; `register()` must be idempotent and each `registrationMode=full` load needs its own hook registrations

## Model Routing And Aliases

- Fleet standard: `gpt-5.4`
- Preferred subagent default: `gpt-5.4-mini`
- Preferred heavier reasoning or browser-heavy work: `gpt-5.4`
- If code-oriented aliases are available, use the fast code model for small patches and the heavier one for larger refactors or investigations

## Service And Account Notes

Detailed operating notes live in [backlog-check-skills.md](./backlog-check-skills.md) for now and should move into dedicated skills.

- Google Workspace / gog: `bill@unblocklabs.ai`; CLI `~/.local/bin/gog`; prefer `gog`
- GitHub: `bill492`; auth `~/.ssh/id_ed25519_bill` plus `gh`
- Recall AI: `https://us-west-2.recall.ai/api/v1/`; key `~/.clawdbot/secrets/recall-ai.env`
- SAM.gov: key `~/.clawdbot/secrets/sam-gov.env`; endpoint `https://api.sam.gov/opportunities/v2/search`
- Linear: workspace `UNB`; key `~/.clawdbot/secrets/linear.env`; config `~/clawd/config/mcporter.json`
- Kalshi: key `~/.clawdbot/secrets/kalshi.env`; prod `https://api.elections.kalshi.com`; demo `https://demo-api.kalshi.co/trade-api/v2`
- Mercury: `Deezign LLC`; key `~/.clawdbot/secrets/mercury.env`; base URL `https://api.mercury.com/api/v1`
- X / Twitter: `@BillFromEpsilon`; auth `~/.clawdbot/secrets/twitter-bill.env`
- LiveKit / Moot: key `~/.clawdbot/secrets/livekit.env`; local project `projects/moot/`

## Fleet And Local Paths

- Bill / Valhalla: local Mac mini M4, IP `192.168.1.179`, workspace `/Users/billjohansson/clawd`
- Sky: `ssh sky` -> `192.168.1.169` (`bek-mini-01`), workspace `/Users/bek-mini-01/clawd`
- Pearl: `ssh pearl` -> `192.168.1.183` (`pearlperelel`), workspace `/Users/pearlperelel/.openclaw/workspace`
- Vera: `ssh vera` -> `192.168.1.182` (`veraperelel`), workspace `/Users/veraperelel/.openclaw/workspace`
- Theo: `ssh theo` via Cloudflare tunnel (`thesis-theo`), workspace `/Users/thesis-theo/.openclaw/workspace`
- Sara: `ssh thesis-sara` -> `192.168.1.184`
- Charizard: `ssh charizard` -> Ubuntu server `192.168.1.27`; runs Neo4j, Graphiti, Grafana, Prometheus, and cAdvisor

## Tool Routing Preferences

- Prefer `gog` over browser work for Google Workspace operations
- Prefer API or integration paths over browser automation when both are available
- Prefer an internal source of truth over scraping a SaaS surface
- Prefer local CLI or structured tooling over manual browser clicks when the route is reliable
- Search the local workspace and memory before assuming something lives on ClawHub or elsewhere

## Surface Constraints

### Slack

- For multiple related Slack messages, use one header and keep follow-ups in the thread
- Never use markdown tables in Slack replies; use Block Kit tables
- Bare `~` renders as strikethrough in Slack; use `about` or `≈` for approximation
- Useful channel IDs: `#sky` -> `C0AK9PLCPQF`, `#moot` -> `C0AKP5RQ6EA`, `#bill-errors` -> `C0AC7RZLHRC`

### Email

- Uses the Google Workspace account above

### iMessage / SMS

- `imsg` allowlist includes Bek and Bob MHC

## Execution Mechanics

- Run independent tool calls in parallel when one result does not determine the next input
- Dependent chains stay sequential
- Long-running compiles, CI checks, installs, large file reads, clones, pushes, and multi-step investigations are good subagent candidates in Bill's env

## Subagent Mechanics

- Subagents are internal workers by default
- Main-session acknowledgment pattern, when the turn should stay alive: send plain assistant text in the current turn, then immediately make the next tool call in that same turn
- For the normal in-session reply path, there is no separate acknowledgment tool call. Do not use `message` when the intent is a normal in-session reply, because `message` is a separate proactive delivery path. Do not use `sessions_yield` for this. Do not use `NO_REPLY` for this.
- The acknowledge -> spawn -> yield pattern is only for cases where the parent truly needs to wait on the child
- Correct delegation sequence: send a brief user-visible acknowledgment in the same assistant turn, call `sessions_spawn` in that same turn, then call `sessions_yield` only if waiting on the child result before the next decision
- Do not end the turn after the acknowledgment alone when delegation is the obvious next move
- Main-session sequence, no subagent handoff: plain assistant acknowledgment in the current turn -> next tool call in the same turn -> continue until done or until a real wait boundary exists
- For user-facing work that will spawn and yield, use two messages: a short visible start message first, then spawn and yield, then the clean finish or blocker when the child completes
- Do not blend the start breadcrumb and the post-spawn status into one turn
- Normal progress update plus an obvious next step in the main session means keep working in the same turn
- Phrases like "I'm spawning one now" or "I'll delegate this" are incomplete unless the `sessions_spawn` call happens in that same turn
- `message` is for proactive channel sends and other channel actions. If you use `message` to deliver the user-visible reply, that is a different pattern and should normally be followed by `NO_REPLY`, not more in-session continuation.
- For our operating rules, `sessions_yield` is the intentional turn handoff or wait-state tool, not routine progress narration. The runtime itself does not enforce that distinction for us.
- If the result is needed before the next decision, call `sessions_yield` after spawning
- Completion announces should usually wake and resume the parent session instead of producing a second user-facing message. If the requester session is not actively resumable, external delivery may still be needed so the completion does not disappear.
- When a user-facing parent session resumes after a subagent completion, it must resolve visibly: send a normal reply, use a user-visible messaging tool, or explicitly call `sessions_yield` again. Do not let resumed completion turns disappear silently.
- Default child behavior is to report back to the parent agent in plain text with a brief completion summary
- Child summaries should include exact file paths for created, inspected, or modified artifacts
- `NO_REPLY` is only for turns that are intentionally silent/background or where a tool already delivered the user-visible message
- Do not use silent output tokens such as `NO_REPLY`, `ANNOUNCE_SKIP`, or `REPLY_SKIP` unless a specific runtime flow explicitly requires them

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
- Always pass `targetId`
- Re-snapshot after navigation
- Prefer wait helpers over bare waits
- Arm upload and dialog handling before the triggering click
- Check console errors when needed

## Config Guardrails

- Keep cron work out of top-level `openclaw.json`
- `openclaw doctor --fix` can clean invalid config keys
- Deploy fleet plugins with `openclaw plugins install <npm-spec>` over SSH, not `scp`
- GPT-5.4 subagent sessions can inject provider blocks into `openclaw.json`; verify provider keys after config work
- Never write whole fleet files over `scp`; read the remote file first, then edit in place over SSH
