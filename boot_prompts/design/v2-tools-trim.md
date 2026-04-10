# v2-tools-trim.md

## Why This Exists

The current fleet `TOOLS.md` files are still heavier than they need to be.

Runtime context already injects:
- skill names plus descriptions
- tool summaries
- full tool schemas

That means `TOOLS.md` does not need to spend many chars teaching generic tool capability, generic workflow discovery, or general platform behavior the model already sees elsewhere.

`TOOLS.md` should mostly carry local truth:
- machine facts
- account and service facts
- channel quirks
- browser/profile quirks
- config hazards
- concrete IDs, paths, hostnames, ports
- local tool-surface behavior that is not obvious from schema alone

## Working Principle

If the model already gets it from injected skills, tool summaries, or tool schemas, cut it.

If it is not machine-local, service-local, surface-local, or runtime-local truth, cut it.

If it is really behavioral doctrine, move it to `AGENTS.md`.

If it is really voice/persona/style, move it to `SOUL.md`.

If it is really identity or org-role framing, move it to `IDENTITY.md`.

If it is really user-specific trust or preference context, move it to `USER.md`.

If it is deep workflow detail, move it to a skill or reference doc.

## High-Probability Trim Targets

### 1. Generic Tool Access

Keep only a minimal pointer:
- check the relevant `SKILL.md`
- there is probably already a how-to there

Do not explain that tools are injected or that skills provide workflows. The runtime already teaches that.

### 2. Generic Tool Mechanics Labels

Likely removable or compressible:
- `Runtime facts:`
- `Spawn flow:`
- `Completion handling:`
- `Message fields:`
- `Browser practices:`

These labels are fine if they make scanning materially easier, but they should earn their token cost.

### 3. Generic Subagent/Message Explanations

The schemas already tell the model:
- `message` exists
- `sessions_spawn` exists
- `sessions_yield` exists
- `NO_REPLY`-adjacent tool usage exists in the surrounding prompt stack

Keep only the local or opinionated operating constraints that matter:
- visible breadcrumb path in normal embedded delivery
- do not announce delegation without actually spawning
- local Slack start/finish message quirks
- child reply shape if it is still paying for itself

### 4. Generic Browser Advice

A lot of the current browser sections repeat broadly true advice:
- re-snapshot after navigation
- prefer wait helpers
- arm uploads/dialogs first
- check console errors

These may be worth moving to a lighter shared baseline or cutting entirely if the browser tool docs already make the behavior clear enough.

Keep only local truth such as:
- dedicated profile names
- headless/headed gotchas
- anti-bot behavior
- shared-browser rules
- CDP readiness requirements

### 5. Repeated Preference Wording

Under routing sections, the heading already implies preference.

Example:
- instead of repeating `Prefer ...` on every bullet, use direct noun phrases
- compress repeated phrases like `when both are available` or `when reliable` when the meaning still survives without them

### 6. Section-Explainer Prose

Cut low-value lines like:
- "this section is the source of truth for..."
- "use this section for..."
- "compact local overflow notes only"

These are prompt-author conveniences, not strong agent instructions.

## What Should Probably Stay

These have proven value and are likely worth keeping:
- exact account names, IDs, slugs, URLs, auth paths
- exact hostnames, SSH aliases, workspaces, ports
- local config hazards and restart-loop notes
- Slack/iMessage/email surface quirks
- local browser profile names and operating rules
- local service contradictions like "Metabase actuals beat Unblock Search if they conflict"
- local routing rules that are not obvious from skills alone

## Proposed V2 Shape For Baseline `TOOLS.md`

Possible tighter shape:

1. `Tool Access`
2. `Machine And Runtime`
3. `Model Routing`
4. `Service And Account Notes`
5. `Routing Preferences`
6. `Surface Constraints`
7. `Subagent Mechanics`
8. `Memory Files`
9. `Browser Caveats`
10. `Config Guardrails`
11. `Debugging Anchors`
12. `Local References`

The key difference is not just section names. It is that each section should default to terse facts, not explanatory prose.

## Node-Level V2 Goal

For node `TOOLS.md` files, aim for:
- baseline mechanics
- plus local machine/runtime truth
- plus local service and surface deltas
- nothing else

If a node file carries deep service playbooks, those should move into skills or reference docs.

## Open Questions For The Next Pass

1. Is the child reply shape still paying for itself, or should it move out of `TOOLS.md`?
2. How much browser generic guidance can be removed before reliability drops?
3. Should baseline `TOOLS.md` become substantially smaller and let node `TOOLS.md` carry more local quirks?
4. Should we create dedicated local reference docs for large service-specific sections to keep boot files thinner?

## Success Criteria

A good v2 trim should:
- reduce chars materially
- keep or improve correctness
- preserve local truth
- reduce prompt-author scaffolding
- avoid moving generic doctrine back into `TOOLS.md`
