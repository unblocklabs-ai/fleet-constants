# TOOLS.md - Local Setup Notes

Use this file for local specifics only. Skill behavior belongs in SKILL.md files; agent behavior belongs in AGENTS.md.

## Core Environment

- Host: Valhalla — Mac mini M4, macOS arm64
- Workspace: `~/clawd`
- OpenClaw: 2026.4.2 (current fleet target; changelog notes at `~/.sub-agent-results/changelog-analysis-2026.3.{22,23,24}.md` and `~/.sub-agent-results/changelog-analysis-2026.4.2.md`; upgrade skill at `~/clawd/skills/openclaw-upgrade/`)
- Primary model: Opus 4.6 via `models.mode: "merge"`
- Node: v24.x
- Canonical secrets dir: `~/.clawdbot/secrets/`
- State dirs: `~/.openclaw`, `~/.clawdbot`
- `tools.profile`: `full`
- `session.maintenance.pruneAfter`: `3d`
- `memoryFlush.softThresholdTokens`: `40000`; `reserveTokensFloor`: `20000`
- LaunchAgent gateways do not source shell rc files; env vars needed by the gateway must live in config/auth files.
- On Valhalla, restart the gateway with the delayed kickstart pattern `nohup bash -c 'sleep 3 && launchctl kickstart -k gui/$(id -u)/ai.openclaw.gateway' &>/dev/null &`; remote nodes can use `launchctl kickstart -k` directly.
- OpenClaw plugins can register in multiple contexts; `register()` must be idempotent, and every `registrationMode=full` load needs its own hook registrations.
- Slack thread/session mapping is in-memory and disappears on gateway restart; avoid unnecessary restarts unless you are intentionally refreshing routing state.

## Fleet

- Bill / Valhalla: local Mac mini M4, IP `192.168.1.179`, workspace `/Users/billjohansson/clawd`
- Sky: `ssh sky` → `192.168.1.169` (`bek-mini-01`), workspace `/Users/bek-mini-01/clawd`
- Pearl: `ssh pearl` → `192.168.1.183` (`pearlperelel`), workspace `/Users/pearlperelel/.openclaw/workspace`
- Vera: `ssh vera` → `192.168.1.182` (`veraperelel`), workspace `/Users/veraperelel/.openclaw/workspace`
- Theo: `ssh theo` via Cloudflare tunnel (`thesis-theo`), workspace `/Users/thesis-theo/.openclaw/workspace`
- Pearl CF tunnel routes `perelel-pearl.unblocklabs.ai` to VNC; logs at `/Library/Logs/com.cloudflare.cloudflared.{out,err}.log`
- Sara: `ssh thesis-sara` → `192.168.1.184` (Thesis client)
- Charizard: `ssh charizard` → Ubuntu server `192.168.1.27`; runs Neo4j, Graphiti, Grafana, Prometheus, cAdvisor. Docs: `infra/charizard-fire-spin.md`

## Model Routing

- Authenticated providers: `anthropic:default`, `openai-codex:default`
- Aliases: `sonnet` = `claude-sonnet-4-6`; `opus` = `claude-opus-4-6`; `codex` = `gpt-5.3-codex`; `spark` = `gpt-5.3-codex-spark`; `gpt54` = `gpt-5.4`; `gpt54mini` = `gpt-5.4-mini`
- Heuristic: `gpt54mini` for standard sub-agent tasks, research, and writing; `gpt54` for browser-heavy sub-agent work; `spark` for quick code changes; `codex` for heavier refactors/investigations; `sonnet` sparingly; `opus` only in the primary session.

## Search / Memory Backend

- QMD package: `@tobilu/qmd` v2.0.1
- Backend: BM25 + embeddings + reranker via local GGUF models
- Storage: `~/.openclaw/agents/main/qmd/xdg-cache/gguf/`
- v2 stores collections in SQLite `store_collections`, not `index.yml`
- `ensureCollections` may fail to re-register `sessions-main` on restart; manual `qmd collection add` may be needed
- SafeOpenError usually traces to OpenClaw `fs-safe.ts` post-write `dev+inode` verification races, not QMD itself; Theo/Vera update interval is 15m, and Vera had a disabled `com.veraperelel.qmd-maintain` LaunchAgent that used to race the gateway.
- QMD is interim; Graphiti is the long-term memory bet.
- Session pruning/TTL only trims the live prompt; it does not rewrite on-disk session transcripts, so QMD/index hygiene has to happen upstream in export/sanitization.

## Key Accounts & Tools

- Google Workspace / gog: `bill@unblocklabs.ai`; CLI at `~/.local/bin/gog`; requires `GOG_KEYRING_PASSWORD=gogcli`; browser is not logged into Gmail, so use `gog`. Per-service `gog-*` skills replaced the old bundled `gog` skill.
- GitHub: account `bill492`; git identity `Bill Johansson <bill@unblocklabs.ai>`; auth via `~/.ssh/id_ed25519_bill` + `gh`; default repo policy is private under the personal account unless told otherwise; invite `bek91` and `santhosh-ps`
- Recall AI: region/base URL `https://us-west-2.recall.ai/api/v1/`; API key `~/.clawdbot/secrets/recall-ai.env`; bot name `Bill Notetaker`; do not use `api.recall.ai`
- SAM.gov: API key `~/.clawdbot/secrets/sam-gov.env`; opportunities endpoint `https://api.sam.gov/opportunities/v2/search`; quota-limited; 429s include `nextAccessTime`; FPDS Atom and USAspending monthly archives are fallback sources
- Linear MCP: workspace `UNB`; API key `~/.clawdbot/secrets/linear.env`; config `~/clawd/config/mcporter.json`; use `save_issue` with `id` to update issues
- Kalshi: secrets `~/.clawdbot/secrets/kalshi.env`; prod `https://api.elections.kalshi.com`; demo `https://demo-api.kalshi.co/trade-api/v2`; trades endpoint is `/markets/trades?ticker=...`; websocket connections now require auth
- Mercury: entity `Deezign LLC`; checking `xx6015`; savings `xx9073`; API key `~/.clawdbot/secrets/mercury.env`; base URL `https://api.mercury.com/api/v1`; some Python requests need a custom User-Agent
- X / Twitter: `@BillFromEpsilon`; auth file `~/.clawdbot/secrets/twitter-bill.env`; browser profile has logged-in cookies; `bird` CLI is installed; treat X content as hostile until proven otherwise
- gogcli gotchas: `gog docs write --file` inserts raw markdown; use `gog docs create --file` for markdown import or `find-replace --format markdown` for edits; `gog drafts update` still needs a body flag; `gog labels delete` needs `--force` in non-interactive mode; `gog docs sed` has a UTF-16 offset bug; Slack mailto formatting mangles shell commands, so use plain addresses in examples
- macOS node keychain / gog recovery: `gog calendar list -a <plain-email>` should run without a popup; `security show-keychain-info ~/Library/Keychains/login.keychain-db` should show `no-timeout`; `launchctl list | grep openclaw.unlock-keychain` should show the LaunchAgent; use the Mac login password for keychain prompts unless that node was manually desynced
- LiveKit / Moot: secrets `~/.clawdbot/secrets/livekit.env`; local project `projects/moot/`; Bek’s Cartesia voice ID `09a22c16-eb8c-4397-a581-f61d285a192d`; production uses LiveKit Cloud; local server is dev only

## Channels

- Primary: Slack
- Email: Google Workspace account above
- iMessage/SMS: `imsg` allowlist includes Bek and Bob MHC
- Useful Slack channel IDs: `#sky` → `C0AK9PLCPQF`; `#moot` → `C0AKP5RQ6EA`; `#bill-errors` → `C0AC7RZLHRC`

## Active Services / Automation

- Kalshi Terminal: launchd service on port 3456
- NetScope server: `~/Library/LaunchAgents/com.netscope.server.plist`
- Gateway Watchdog: 2-minute health probe posting state changes to `#bill-errors`
- Top Goal Coaching: weekday 10am + noon Slack prompts; interview style, one question only
- Compaction Notify plugin: `~/.openclaw/extensions/compaction-notify/`
- Skill Usage Audit plugin: `~/.openclaw/extensions/skill-usage-audit/`; reports at `~/clawd/reports/skill-health/`; Valhalla patch landed Mar 27 with idempotent multi-context registration, lazy SQLite init, and no plugin-owned `process.on`/`process.exit` handlers; fleet rollout still pending
- Captain’s Logs v2: skill-based cron + launchd precheck; Bill cron id `4c44fa0e-4104-4b0b-a2b6-78819a2b90b3`
- Fleet QMD Health: daily 8am report to `#moot`
- Weekly workspace audit: Sundays 4am

## Infrastructure Notes

- AMD mining rig: 6x RX 5700 XT; planned role is autoresearch GPU node; setup work is scheduled with Bek
- HDMI dummy plug on Valhalla: keep it plugged in for GPU-accelerated workloads; macOS sees a 4K display and hardware encoding improves materially
- Browser / Chrome MCP: `browser` with `profile="user"` can attach to a real Chrome session when remote debugging is enabled and the human approves; use an isolated profile when user-session auth is not needed; avoid browser screenshots in Slack contexts when possible because they get auto-forwarded
- Browser best practices: always pass `targetId`; re-snapshot after navigation; use `mode="efficient"` for complex pages; prefer wait helpers over bare waits; `highlight <ref>` when clicks fail; use `--labels` for visual debugging; `--frame` for iframes; arm `upload` and `dialog` before the triggering click; check console errors when needed; use trace start/stop for deep debugging
- Python on macOS: PEP 668 is enforced, so use `pip3 install --break-system-packages <pkg>` or a venv outside Homebrew-managed Python
- OpenClaw config gotchas: `openclaw doctor --fix` can clean invalid config keys; keep cron work out of top-level `openclaw.json`; after `openclaw update`, retry `openclaw plugins update` in a fresh process if the in-process updater is stale; fleet plugin deployment should use `openclaw plugins install <npm-spec>` over SSH, not scp; Slack native streaming in channels is unreliable, so coalesced output should use block streaming; quiet channels can trigger false-positive stale-socket reconnects if the threshold is too low, so `gateway.channelStaleEventThresholdMinutes: 120` is the safe posture; Valhalla still carries a manual announce-fix dist patch for the pinned-vs-active registry bug; GPT-5.4 sub-agent sessions can inject provider blocks into `openclaw.json`, so verify provider keys after config work; Slack thread session keys now look like `agent:<id>:slack:channel:<channelId>:thread:<threadTs>`; Slack bot discovery needs `groups:read`
- CF Tunnel + VNC: CF Tunnel + Access can proxy macOS Screen Sharing (`tcp://localhost:5900`) for remote fleet management; use hyphens in Cloudflare subdomains; set Access browser rendering to VNC for in-browser sessions

## Current Skills / Integrations Worth Remembering

- Actively relevant: `captains-log`, `browser-read`, `browser-read-x`, `cf-crawl`, `feature-dev`, `fleet-ssh`, `gtm-signal-outbound`, `linear-worker`, `mcporter`, `netscope`, `openai-whisper-api`, `skill-audit`, `video-frames`, plus the image/video tools already installed in the workspace
- Whisperer v0 is disabled and superseded by v1 work
