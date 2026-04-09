# TOOLS.md

Environment facts and tool mechanics. Reference this, do not free-remember it.

## Tool Access

OpenClaw injects the active tool surface. Skills provide workflows, playbooks, and routing guidance. Check the relevant `SKILL.md` when the task depends on a specific workflow or tool pattern.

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

## Memory Files

File paths, formats, and loading constraints.

Typical entries:
- Daily note location.
- Root `MEMORY.md` location.
- Whether daily notes are append-only.
- Whether long-term memory is curated or raw.
- Any environment-specific privacy or context constraints around loading memory files.

If a note is really a retrieval philosophy, put it in `AGENTS.md`. If it is about where files live or when they are safe to load in this environment, it belongs here.

## Local Environment

Canonical paths, aliases, and runtime facts for this machine.

Typical entries:
- Home and workspace paths.
- Secrets or auth-file locations.
- Log directories.
- Service hostnames, ports, or store slugs.
- Model aliases that actually exist on this agent.
- Canonical account IDs or workspace IDs.

Populate this section with exact local facts. Omit anything that is not real on the current agent.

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

## Config Guardrails

Local hazards around config, gateway behavior, plugin updates, cron storage, secrets, or launch agents.

Good entries are concrete:
- where cron jobs actually live
- which config file is canonical
- which validation step must happen before writing config
- which deployment path is safe versus unsafe
- which mistake has caused restart loops before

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

<population_rules>
Populate this file with concrete local facts, not vague summaries.
Prefer exact paths, IDs, aliases, hostnames, and service names when they matter.
Omit empty sections instead of filling them with placeholders.
Keep entries terse and scannable.
If a note stops being local or tool-specific, move it out of TOOLS.md.
</population_rules>
