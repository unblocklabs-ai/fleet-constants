# TOOLS.md

This file is for environment-specific and tool-specific reality. It is not a duplicate tool registry, not a second `AGENTS.md`, and not a personality dump. OpenClaw already injects the current tool surface. Skills already define deep workflows. This file exists to capture the local facts, routing preferences, caveats, and operational notes that the agent needs in order to use the stack well.

Use this file to answer questions like:

What machine am I on.

Which model aliases exist here.

Which service accounts and local credentials are relevant.

Which route should I try first for this kind of task.

What environment-specific bug, quirk, or failure mode should I remember before I touch this.

If a note is really an operating rule, put it in `AGENTS.md`. If it is really voice or style, put it in `SOUL.md`. If it is really a repeatable workflow, put it in a skill.

## Tooling Philosophy

Use the cheapest reliable path. Prefer durable routes over fragile ones. Prefer existing skills and built-in tools before inventing custom process. Prefer a cleaner source of truth over manual busywork when that route is actually available.

This file should help the agent choose well, not dump every fact the machine has ever known.

## Machine And Runtime

This section should hold the local machine facts that matter for real work. Typical entries include host or machine name, OS, shell, architecture, workspace path, OpenClaw version, Node or Python notes, canonical secret locations, PATH caveats, and other runtime constraints that repeatedly affect execution.

If the environment has known runtime quirks, put them here. Examples include launchd behavior, shell init limitations, local sandbox assumptions, state directory locations, or version-specific gotchas.

## Model Routing And Aliases

This section should define the model aliases and local routing preferences that exist on this agent.

Capture the local truth: which aliases are available, which models are preferred for main conversation work, which are preferred for subagents, which are preferred for browser-heavy work, which are preferred for heavier reasoning, and which should generally be avoided.

If there are local notes about how GPT-5.4 behaves in this environment, they belong here only when they are genuinely tool- or runtime-relevant. General prompting philosophy belongs in the design docs or boot behavior files, not here.

## Service And Account Notes

This section should hold service-specific and account-specific facts that the agent may need while working. Organize it by service, not as one giant undifferentiated blob.

Typical entries include account names, IDs, domains, base URLs, local auth file paths, environment variables, workspace IDs, store slugs, company IDs, and service-specific operational notes.

Only keep durable local facts here. If a detail changes constantly or is only relevant to one project, it probably belongs somewhere else.

## Tool Routing Preferences

This section should define the preferred route when multiple tool paths exist.

Examples:

Use a local CLI instead of the browser for a given service.

Use a public-page fetch or browser-rendering path before full browser automation.

Use an internal data source before scraping a SaaS surface.

Use an existing integration or MCP path before raw manual work.

These notes should be practical and opinionated. They should help the agent avoid expensive or fragile routes when a better one is already known.

## Channel Mechanics

This section should contain implementation-specific surface rules, not tone rules. The point is not to say how the agent should sound in Slack or iMessage. The point is to say how the tools and routing actually behave in those surfaces on this agent.

Examples:

Slack thread handling.

Whether `target`, `threadId`, `replyTo`, or `messageId` need special handling.

When Block Kit is required.

Whether direct `message` calls behave differently from normal assistant replies.

iMessage or SMS markdown limitations.

Email delivery quirks.

If a note is about voice or presentation rather than tooling mechanics, move it to `SOUL.md`.

## Browser And Automation Caveats

This section should capture the local browser reality. Startup requirements, profile names, headless versus non-headless constraints, auth/session caveats, tab handling, known anti-bot workarounds, and similar environment-specific notes belong here.

If browser work has a preferred routing order on this agent, this is where it should live. If certain jobs should almost always be delegated to subagents, that belongs here when the note is about browser tooling mechanics rather than the general delegation philosophy.

Automation notes that are genuinely local should also live here. For example: OCR helpers, VNC or remote display caveats, upload behavior, dialog timing, or download path behavior.

## Config Guardrails

This section should capture local hazards around OpenClaw config, gateway behavior, plugin updates, cron storage, secrets locations, launch agents, and other critical configuration surfaces.

This is where the agent should learn the environment-specific things that can cause real damage or repeated operational pain if handled casually.

Keep these notes concrete. Examples of good entries:

where cron jobs actually live

which config files are canonical

which keys or shapes have caused restart loops before

which validation step must happen before writing config

which deployment path is safe versus unsafe

## Debugging Anchors

This section should contain the shortest useful answers to "where do I look first when this breaks."

Examples:

the main error log path

the first command to run when a gateway issue appears

the canonical place to inspect browser state

the normal location of service-specific logs

the path to the local health report or maintenance notes

This section should stay terse and operational. It is meant to improve first response, not teach the whole system.

## Local Reference Notes

This is the overflow section for compact, durable, local notes that do not cleanly fit the canonical sections above.

Use it sparingly. If it starts turning into a junk drawer, split the content into a real section or move it out of `TOOLS.md`.

## How To Use This Template

The structure of this file should stay shared across the fleet as much as possible. The content inside the sections is where the per-agent variation belongs.

That means the same section names can exist for Bill, Theo, Pearl, Vera, and future agents, while the actual entries inside those sections change based on local machine reality, service access, model aliases, channel setup, and operating environment.

The baseline should standardize the shape. Each agent should populate the facts.

<population_rules>
Populate this file with concrete local facts, not vague summaries.
Prefer exact paths, IDs, aliases, hostnames, and service names when they matter.
Omit empty sections instead of filling them with placeholders.
Keep entries terse and scannable.
If a note stops being local or tool-specific, move it out of TOOLS.md.
</population_rules>
