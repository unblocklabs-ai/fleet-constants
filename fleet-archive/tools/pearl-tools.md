# TOOLS.md — Local setup notes (Pearl)

Skills define *how* tools work. This file is for **machine/service specifics** that are unique to this setup.

## My machine
- **Hardware:** Mac mini (Apple Silicon) in Bek’s server rack
- **User:** `pearlperelel`
- **OS:** macOS 26.3.1 (arm64)

## OpenClaw
- **CLI:** `~/.npm-global/bin/openclaw`
- **Config:** `~/.openclaw/openclaw.json`
- **Workspace:** `~/.openclaw/workspace/` (git repo)
- **Docs:** `~/.npm-global/lib/node_modules/openclaw/docs`

## Secrets (one source of truth)
- **Canonical location:** `~/.openclaw/secrets/` (dir 700, files 600)
- **OpenClaw-managed:** `~/.openclaw/secrets.json`, `~/.openclaw/credentials/` (don’t edit)
- **Provider auth tokens:** `~/.openclaw/agents/main/agent/auth-profiles.json` (LaunchAgent can’t see shell env)

### Known secret files
- `asana.env` (ASANA_PAT / ASANA_PASSWORD)
- `brave.env` (BRAVE_API_KEY)
- `dashsocial.env` (DASHSOCIAL_EMAIL / DASHSOCIAL_PASSWORD)
- `github.env` (GH_TOKEN)
- `gmail.env` (GMAIL_PASSWORD)
- `gog.env` (GOG_KEYRING_PASSWORD)
- `gorgias.env` (GORGIAS_SUBDOMAIN / API_EMAIL / API_KEY / DASHBOARD_PW)
- `justworks.env` (JUSTWORKS_USERNAME / PASSWORD / EMAIL)
- `kase.env` (KASE_URL / USERNAME / EMAIL / PASSWORD)
- `looker.env` (LOOKER_URL / EMAIL / PASSWORD)
- `quickbooks.env` (QUICKBOOKS_PASSWORD / PHONE)
- `ramp.env` (RAMP_PASSWORD)
- `shopify.env` (SHOPIFY_EMAIL / PASSWORD / STORE + 10 recovery codes)
- `social-accounts.env` (FB/IG/TikTok credentials)
- `totp.env` (TOTP seeds — JUSTWORKS, SHOPIFY)
- `unblocklabs.env` (UNBLOCKLABS_API_KEY)
- `vera_rsa_key.p8` (RSA private key for Snowflake auth)

## Google Workspace (gogcli)
- **Account:** `pearl@perelelhealth.com`
- **Keyring:** file backend (`~/Library/Application Support/gogcli/config.json`) — Keychain can hang headless
- **OAuth client:** `~/Library/Application Support/gogcli/credentials.json`
- **Reminder:** export `GOG_KEYRING_PASSWORD` from `~/.openclaw/secrets/gog.env` before running `gog ...`

## Google Docs — Markdown → Google Doc
Moved to the `md-to-gdoc` skill. Use `scripts/md_to_gdoc.py` for the full pipeline.

## Model routing (house defaults)
- Primary: `anthropic/claude-opus-4-6` (opus)
- Browser/tool-heavy sub-agent: `openai-codex/gpt-5.4` (gpt54)
- Research/writing sub-agent: `openai-codex/gpt-5.2` (gpt5)
- Code sub-agent: `openai-codex/gpt-5.3-codex` / `...-spark`

## Sub-agents vs background shell jobs
- **`sessions_spawn` creates a sub-agent session, not a shell process.** It returns an accepted child session immediately, and completion is push-based.
- **Do not treat `sessions_spawn` like backgrounded `exec`.** A spawned sub-agent is delegated agent work, not proof that some CLI command finished successfully.
- **Do not busy-poll sub-agent/session status** with `sessions_list`, `sessions_history`, or similar loops. Inspect only on demand when you need to steer, debug, or stop work.
- **Use `exec` + `process` for background shell commands.** If a shell command is still running after the initial `exec`, track it with the returned process session id.
- Mental model: **`sessions_spawn` = delegate agent work; `exec` + `process` = manage background shell work.**

## Workspace hygiene
- **Disposable artifact buckets:** `tmp/downloads/`, `tmp/exports/`, `tmp/subagent-artifacts/`, `trash/`
- **Legacy ephemeral bucket:** `.sub-agent-results/` (inventory + retention-managed; do not treat as durable storage)
- **Rule:** If a file is a one-off download/export/screenshot/temp result, create it in a disposable bucket first. If it matters long-term, move it to a durable home.

## Browser
- **Always use the OpenClaw managed browser** via the `browser` tool (agent) or `openclaw browser` CLI. Default profile is `openclaw` — omit `profile` param.
- **Config:** `headless: false` (changed 2026-03-31 per Bek — non-headless avoids Cloudflare bot detection).
- **Never use `profile="user"`** — there's no logged-in user session, so attaching to "user Chrome" will always fail.
- **Never use Peekaboo, Safari, or native macOS UI automation for web browsing.** The `browser` tool is the only correct path. Peekaboo is for non-browser macOS UI automation only.
- Sub-agents doing browser work must be explicitly told: "Use the `browser` tool for all web automation. Do NOT use Peekaboo, Safari, or native screen capture."
- The browser plugin must be enabled in config (`plugins.entries.browser.enabled: true`) and the gateway restarted for the tool to be available.

## Slack — resolving user IDs
- The `member-info` action requires a `userId` — it can't search by name.
- To find a user's Slack ID when you only have their display name:
  1. **Thread context:** Check `parent_user_id` in thread replies (it's the thread starter's ID).
  2. **Read messages:** Use `message(action=read)` on the channel/thread — each message object has a `user` field with the Slack ID.
  3. **Inbound metadata:** The `sender_id` in conversation context gives you the current sender's ID.
- Once you have the ID, use `message(action=member-info, userId=<ID>)` to get full profile details.

## Snowflake
- **Account:** `dbb11454.us-east-1`
- **User:** `VERA`
- **Role:** `AI_READER_VERA` (read-only)
- **Warehouse:** `REPORTING_WH`
- **Auth:** RSA key pair (`~/.openclaw/secrets/vera_rsa_key.p8`)
- **Python connector:** `snowflake-connector-python 4.4.0` (installed globally)
- **Config helper:** `skills/snowflake/scripts/snowflake_config.py` — `from snowflake_config import get_connection`
- **Databases:** ANALYTICS (primary — `PROD` schema), RAW, SNOWFLAKE, SNOWFLAKE_LEARNING_DB, STREAMLIT_APPS
- **Key tables (ANALYTICS.PROD):**
  - `DIM_SHOPIFY_ORDERS` — order-level data with discount codes, dates, prices
  - `DIM_CUSTOMERS` — customer dimension
  - `FCT_FAIRING_RESPONSES` — post-purchase survey (HDYHAU) responses
  - `STG_FAIRING__RESPONSES` / `STG_FAIRING__QUESTIONS` — raw Fairing data
  - `DIM_FLAT_SHOPIFY_ORDERS` — denormalized order view
  - `DIM_CUSTOMER_LIFETIME_VALUE` — LTV metrics
  - `DIM_CUSTOMER_SUBSCRIBER_RETENTION` — subscription retention
- **Statement timeout:** 10 minutes (set in config helper)
- **Skill:** `skills/snowflake/` (run_query, describe_object, search_catalog, introspect_report)

## Account creation policy
- **Always try Google SSO first** when creating new accounts (pearl@perelelhealth.com).
- Email/password signup is a **last resort** — only use it when SSO isn't available.

## Service notes

### Impact Radius
- **Access:** Google SSO (pearl@perelelhealth.com)
- **Dashboard:** https://app.impact.com/secure/advertiser/engage/aview.ihtml
- **Key report:** Reports → Performance → Performance by Partner (daily affiliate + ShopMy spend)
- **API creds:** `~/.openclaw/secrets/impact.env` (Account SID, Auth Token, Advertiser ID 5071505, Program ID 22949)
- **API note:** API `Payout` field does NOT match UI `Action Cost` — use browser for accuracy
- **UI extraction:** Internal report engine endpoints (`queryBeta.report`, `totals.report`) with field `actionzzzcost` match the UI exactly. See `skills/offline-spend-airtable/scripts/impact_extract.js`.

### Airtable
- **Access:** Google SSO (pearl@perelelhealth.com)
- **PAT:** `~/.openclaw/secrets/airtable.env` (AIRTABLE_PAT)
- **Daily Offline Spend base:** `appJGg8Ytk0dHs0fP` / table `tbl1NPprim2gxl6L9`

### Shopify
- **Store:** `perelelhealth` (Shopify admin)
- **Creds:** `~/.openclaw/secrets/shopify.env`
- **TOTP:** `SHOPIFY_TOTP_SECRET` in `totp.env`
- **Recovery codes:** 10 backup codes in `shopify.env`

### Gorgias (CX platform)
- **Subdomain:** `perelelhealth` → `https://perelelhealth.gorgias.com`
- **API access:** email + API key in `gorgias.env`
- **Browser access:** dashboard email + password in `gorgias.env`

### Justworks (HR/Payroll)
- **Creds:** `~/.openclaw/secrets/justworks.env`
- **TOTP:** `JUSTWORKS_TOTP_SECRET` in `totp.env`

### Ramp (Expense management)
- **Creds:** `~/.openclaw/secrets/ramp.env`

### Figma
- **Access:** SSO via Google (`pearl@perelelhealth.com`)
- **URL:** https://www.figma.com

### Asana
- **PAT:** `~/.openclaw/secrets/asana.env`
- **API base:** `https://app.asana.com/api/1.0/`
- **MCP server:** `@roychri/mcp-server-asana` via mcporter (configured in `config/mcporter.json`)

### QuickBooks Online
- **Company:** Perelel Inc
- **URL:** https://app.qbo.intuit.com

### Dash Social
- **URL:** https://app.dashsocial.com
- **Creds:** `~/.openclaw/secrets/dashsocial.env`

### Social Accounts (FB/IG/TikTok)
- **Facebook:** `Pearl Miller` account
- **Instagram:** `pear_lmiller`
- **TikTok:** email in `social-accounts.env`
- **Purpose:** social monitoring, competitive research

### Recharge (Subscription Management)
- **Access:** AgentPass proxy (read-only) + browser (email + pw in macOS keychain)
- **API proxy:** `https://agents.unblocklabs.ai/api/proxy/recharge/{path}` with `x-api-key` header
- **Upstream:** `https://api.rechargeapps.com`
- **Permissions:** read (subscriptions, customers, addresses, charges, orders)
- **Skill:** `skills/recharge/`
- **Browser admin:** `https://admin.rechargeapps.com/` (for exports and UI tasks the API can't cover)

### Looker
- **URL:** `https://perelel.cloud.looker.com`
- **Account:** `pearl@perelelhealth.com` (browser login only — no API client ID/secret)
- **Creds:** `~/.openclaw/secrets/looker.env`
- **Access level:** Can view dashboards. Explore access appears restricted (permission denied on direct explore URLs).
- **Workaround:** Use Snowflake directly for data that feeds Looker (same underlying tables).

### KASE / ShippingTree
- **URL:** https://app.shippingtree.co
- **Export quirk:** CSV downloads may be gzip-compressed — always `file` + `gunzip` if needed

## 2FA / TOTP
- **Helper:** `scripts/totp.sh SERVICE_NAME` (reads `SERVICE_TOTP_SECRET` from `~/.openclaw/secrets/totp.env`)
- **Python venv:** `~/.openclaw/venv/` (has `pyotp`)
- **Security:** never print TOTP *secrets* to chat; only ephemeral 6-digit codes during login flows