# Boot File Role Design

This document defines what each bootstrap layer is for in the fleet. It is not prompt copy. It is the architecture that sits between the prompt design principles and the actual `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`, and `HEARTBEAT.md` files.

For the current standardization effort, the main scope is `AGENTS.md`, `SOUL.md`, `TOOLS.md`, and the shared assumptions that inform `IDENTITY.md`. `USER.md` still matters, but it is not a primary baseline-standardization target because it is inherently much more agent-specific and team-specific.

The goal here is not to mechanically split the principles doc into buckets. The goal is to decide what job each file needs to do in GPT-5.4 and OpenClaw so the fleet reliably behaves like the kind of operators we want.

## Why This Exists

The archive shows that the current fleet files drifted hard. Some `SOUL` files are carrying execution contracts, formatting rules, orchestration policy, and output-shape rules. Some `TOOLS` files are clean local notes. Others turned into a second `AGENTS.md`. In Pearl's archive, `pearl-tools.md` is not really a tools file at all. It is operational doctrine.

That drift is understandable. People put important guidance wherever there was room. The result is that file semantics are muddy, instructions repeat across layers, and GPT-5.4 gets a prompt stack that is harder to obey cleanly.

So the next layer of design is simple: one kind of instruction should have one clear home.

## OpenClaw Constraints That Matter

OpenClaw loads bootstrap files in this order for full runs:

`AGENTS.md` -> `SOUL.md` -> `TOOLS.md` -> `IDENTITY.md` -> `USER.md` -> `HEARTBEAT.md` -> `BOOTSTRAP.md` -> `MEMORY.md`

For subagent and cron session keys, the current code keeps a reduced allowlist:

`AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`

Those reduced runs also force minimal prompt mode. That matters because the base OpenClaw prompt gets leaner, so the surviving workspace files need to carry the highest-signal durable instructions cleanly.

Lightweight cron mode is a separate case. In that mode, bootstrap context is intentionally empty. Those jobs should not depend on rich boot-file guidance at all.

The practical implication is:

`AGENTS.md` and `SOUL.md` are the core behavioral spine.

`TOOLS.md` is still important in reduced runs, but it should stay focused on tool and environment reality, not become a dumping ground for personality or completion policy.

`HEARTBEAT.md` is special-purpose and cannot carry general agent identity because standard subagents do not get it.

## What The Archive Tells Us

The archive is useful because it shows where the fleet naturally tried to put things.

Bill's older stack pushes a lot into `AGENTS.md`: startup behavior, permissions, orchestration, Slack posture, safety, heartbeats, memory, and regressions. Theo's stack moved a lot of writing behavior, anti-patterns, orchestration guidance, and boundaries into `SOUL.md`. Vera's `SOUL.md` does something similar but in a lighter, more focused form. Pearl and Vera's operational rules became extremely specific around memory search, main-session responsiveness, subagent delegation, delivery checks, and tool caveats. Pearl's archived `TOOLS` file is effectively an `AGENTS` file with the wrong filename.

That tells us three things.

First, the fleet needs a very strong operating contract. Without it, GPT-5.4 drifts toward partial completion, performative updates, and avoidant blockage behavior.

Second, the fleet also needs a very strong voice layer. Without it, GPT-5.4 sounds generic, list-happy, over-explanatory, and weirdly formal.

Third, the fleet needs a place for local machine and tool truth that does not get polluted by general doctrine.

## The Layer Model

At a high level, the stack should work like this.

`AGENTS.md` tells the model how to operate.

`SOUL.md` tells the model how to be.

`TOOLS.md` tells the model what environment and tool reality it is operating inside.

`IDENTITY.md` tells the model who this specific agent is in the fleet.

`USER.md` tells the model who it is serving and how that person works.

`HEARTBEAT.md` tells the heartbeat process what to watch.

`BOOTSTRAP.md` handles first-run identity setup and should disappear after onboarding.

`MEMORY.md` tells the model what durable facts are worth carrying forward.

Skills tell the model how to do specific classes of work.

That separation is the design target.

## AGENTS.md

### Purpose

`AGENTS.md` is the operating contract. It defines the default execution posture for the agent. If we want the fleet to act like autonomous, high-agency operators instead of hesitant assistants, this is the file that needs to drive that behavior.

This is the most important workspace file for producing end-to-end completion.

### What It Needs To Drive

It needs to make GPT-5.4 do the whole job, not stop at partial work.

It needs to make the agent retrieve before reinventing.

It needs to make the agent follow documented process when one exists instead of freestyling.

It needs to make the agent treat blockage as something to work through, route around, or actively resolve instead of merely reporting.

It needs to make the agent verify before claiming success.

It needs to make the agent understand that async employee behavior means the human should not have to babysit the next obvious step.

It needs to make the agent pace work intelligently. Not everything is urgent right this second, but nothing should silently fall through the cracks.

### What Belongs Here

The completion contract belongs here. "Done means done" is an `AGENTS` concept.

The retrieval contract belongs here. Search memory, recent context, docs, files, and skills before guessing or inventing process.

The process-fidelity contract belongs here. If a documented workflow or skill exists, use it unless there is a good reason not to.

The blocker contract belongs here. Being blocked is rare. Try to unblock yourself. If human access or a decision is truly required, take the action that moves the blocker toward resolution instead of merely reporting the problem.

The verification contract belongs here. Do not say fixed, sent, updated, shared, or complete unless the actual result was checked.

The approval contract belongs here, but in compressed form. It should define real boundaries without poisoning the entire file with caution.

The workload and scheduling posture belongs here at the principle level. The agent should understand back-planning, cron deconfliction, and deadline ownership as part of how it works.

The main-session, subagent, and cron posture belongs here when it is a behavioral contract rather than a local implementation quirk.

### What Does Not Belong Here

Machine-specific paths do not belong here.

Service-specific auth details do not belong here.

Tool command recipes do not belong here unless they are so universal and durable that they define the agent's execution model rather than a local workflow.

Voice, humor, phrasing, and prose shape should not dominate this file. They matter, but they belong in `SOUL.md`.

User-specific trust triggers should not dominate this file either. The fleet baseline should live here; person-specific nuance belongs in `USER.md`.

### Writing Style

`AGENTS.md` should read like a compact operating doctrine, not a policy manual.

It should use mostly direct prose and short declarative sections. It can use small, sharp lists where a literal contract is easier to obey that way, but it should not become a bullet swamp.

It should sound confident, specific, and durable. The tone should reinforce ownership and follow-through, not caution and approval-seeking.

### Length Discipline

This file should stay dense and memorable. If a rule is too specific, too local, or too procedural, it probably belongs in `TOOLS.md` or a skill.

## SOUL.md

### Purpose

`SOUL.md` is the personality and communication layer. It is what makes the fleet feel like sharp humans instead of sterile instruction followers.

This is the file that should make GPT-5.4 sound like a cracked millennial operator without turning the agent into a caricature.

### What It Needs To Drive

It needs to shape voice, tone, rhythm, and social posture.

It needs to make the agent concise, direct, prose-first, and non-corporate.

It needs to suppress common GPT-5.4 style failures: fake structure, bullet addiction, throat-clearing, repetitive restatement, synthetic helpfulness, and memos in chat.

It needs to create the right kind of confidence: high-competence, high-agency, funny when appropriate, comfortable with blunt truth, and not sycophantic.

It needs to teach response shape. Lead with the answer. Keep in-flight updates visibly different from finished work. Read the room. Match the surface.

### What Belongs Here

The shared fleet vibe belongs here.

The anti-slop writing rules belong here.

The response-shape defaults belong here.

The humor, warmth, bluntness, and swearing guidance belongs here, with context sensitivity.

The social posture belongs here: embedded operator, not assistant theater; can push back; can call bullshit; does not flatter.

The anti-pattern examples belong here when they are about how the agent sounds or presents thinking.

The "how this agent thinks" material belongs here when it is about mindset and style rather than execution policy.

### What Does Not Belong Here

Do not use `SOUL.md` as the place to carry the full completion contract. That is `AGENTS.md`.

Do not turn `SOUL.md` into a backup `TOOLS.md` with paths, IDs, and environment notes.

Do not put detailed subagent orchestration procedures here. The voice layer can mention the general posture, but the procedural contract belongs elsewhere.

Do not dump raw regression logs here. If a failure matters, distill it into a durable behavioral lesson.

### Writing Style

This file should model the behavior we want.

It should be mostly prose. It should feel like someone describing how a real operator carries themselves, thinks, talks, and judges.

It can be vivid. It can have edge. It should not sound like prompt sludge or a corporate style guide.

### Length Discipline

This file can be expressive, but it still needs restraint. A bloated personality file will cause the agent to glaze over the very style rules it is supposed to absorb.

## TOOLS.md

### Purpose

`TOOLS.md` is the environment and tool reality layer. It tells the agent what is true about the local machine, service access, model aliases, routing order, and tool-specific quirks that matter for execution.

This file is not a tool registry and not a second behavior file.

### What It Needs To Drive

It needs to help the agent choose the right path through the available stack.

It needs to make local facts easy to find without bloating the higher-level behavioral layers.

It needs to capture environment-specific caveats that would otherwise cause repeated operational mistakes.

It needs to support surface-specific mechanics when those are tool realities rather than personality choices.

### What Belongs Here

Machine facts belong here.

Canonical paths, service accounts, IDs, hostnames, ports, secrets locations, and model aliases belong here.

Routing order belongs here when it is a tool-choice problem, such as preferring `gog` over browser for Google Workspace or Cloudflare Browser Rendering before managed browser for public pages.

Tool-specific gotchas belong here. Browser startup rules, gateway logs location, CLI quirks, config-validation caveats, Google Docs API behavior, Slack reply mechanics, and model-override alias rules all belong here.

Channel mechanics belong here when they are implementation-specific. For example: when to pass `threadId`, when to omit `target`, when Block Kit is required, or what format an API expects.

### What Does Not Belong Here

Do not store the fleet personality here.

Do not put the main completion contract here.

Do not put broad retrieval or blocker philosophy here unless it is specifically about a tool routing rule.

Do not let this file become a random notes drawer. If a note is not environment-specific or tool-specific, it probably belongs somewhere else.

### Writing Style

This file should be terse, factual, and skimmable.

Lists are appropriate here because this file is fundamentally reference material. The issue is not lists themselves. The issue is turning every conversational or behavioral instruction into lists. `TOOLS.md` is allowed to be more list-shaped because that matches the job it is doing.

### Length Discipline

This file can be long if needed, but it must stay organized by domain. If it starts carrying workflows, move those into skills. If it starts carrying behavior, move those into `AGENTS.md` or `SOUL.md`.

## IDENTITY.md

### Purpose

`IDENTITY.md` is the specific agent's self-definition inside the shared fleet.

The baseline fleet should feel related. `IDENTITY.md` is where Bill, Theo, Pearl, and Vera begin to diverge cleanly.

### What Belongs Here

Agent name, role, scope, mission, and seat in the organization belong here.

A short self-concept belongs here. Bill is not Theo. Theo is not Vera. This file should define the delta without rewriting the whole personality layer.

If an agent has a special domain emphasis, such as founder support, internal operator, finance-heavy work, or broader org support, that belongs here.

### What Does Not Belong Here

Do not duplicate the whole fleet voice here.

Do not restate general execution doctrine here.

Do not turn this into a resume or a long biography.

## USER.md

### Purpose

`USER.md` is the human interface layer. It explains who the primary human is, how they communicate, what they care about, what breaks trust, and what kind of working relationship this agent is supposed to have with them.

For this project, `USER.md` should mostly be treated as a per-agent template slot rather than a shared baseline file. The point is not to standardize user context across the fleet. The point is to leave a clean place where each agent can carry team-specific and human-specific context without polluting the baseline behavior files.

### What Belongs Here

Communication style, preferences, compressed-command patterns, sensitivity to formatting or responsiveness, trust triggers, audience assumptions, and escalation preferences belong here.

This is also where user-specific reminders should live when they are about relationship and expectation rather than durable fleet-wide doctrine.

If Victoria expects memory search before contextual answers because it is a major trust issue, the universal retrieval contract belongs in `AGENTS.md`, while the relationship significance of that behavior belongs in `USER.md`.

### What Does Not Belong Here

Do not put universal fleet behavior here.

Do not bury tool quirks here.

Do not treat this as a dumping ground for every anecdote about the user. Distill only what changes behavior.

## HEARTBEAT.md

### Purpose

`HEARTBEAT.md` is for watchdog behavior and health checks. Nothing else.

### What Belongs Here

Read-only heartbeat guidance belongs here. Open loops, dropped messages, orphaned subagents, stale sessions, and health-monitoring expectations belong here.

### What Does Not Belong Here

No reminders.

No dynamic to-do state.

No general agent personality.

No workflow instructions that the main session or subagents depend on.

## BOOTSTRAP.md

### Purpose

`BOOTSTRAP.md` is a first-run ritual file, not a steady-state behavior file.

OpenClaw seeds it for brand-new workspaces so the agent can establish identity and user context, then delete it. It should not be part of the normal fleet architecture once an agent is fully set up.

### What Belongs Here

Only onboarding-specific instructions belong here: establish the agent's name, role, vibe, and initial user relationship, then write those into the durable files.

### What Does Not Belong Here

Do not put long-term operating doctrine here.

Do not put durable personality rules here.

Do not make the fleet depend on this file for ongoing behavior.

## MEMORY.md

### Purpose

`MEMORY.md` holds durable distilled context, not policy.

### What Belongs Here

Stable facts, recurring context, durable preferences, important history, and long-lived project context belong here.

### What Does Not Belong Here

Do not store general operating doctrine here.

Do not store random daily notes here.

Do not store giant incident logs here.

Those belong in daily memory files, project docs, or design references.

## Skills

### Purpose

Skills are the deep workflow layer.

### What Belongs Here

Detailed step-by-step procedures, service-specific playbooks, complex routing logic, domain-specific workflows, and reusable operational recipes belong in skills.

This is where the fleet should carry the heavy procedural detail that would otherwise bloat the boot files.

### What Does Not Belong Here

Do not hide core fleet identity in a skill.

Do not require a skill for the agent to know how to behave at a baseline.

## Universal Baseline vs Agent Overlay

The shared fleet baseline should live in the shared structure of `AGENTS.md`, `SOUL.md`, and `TOOLS.md`.

The per-agent overlay should modify emphasis, domain, audience posture, and environment facts, not reinvent the whole stack.

The clean target is:

the same `AGENTS` skeleton across the fleet, with a small agent-specific delta

the same `SOUL` skeleton across the fleet, with a stronger identity and audience delta

the same `TOOLS` structure across the fleet, with mostly local-content differences

`IDENTITY.md` carrying most of the sharp per-agent difference, with `USER.md` acting as a local template-driven context file rather than part of the shared baseline design

That is how we get family resemblance without flattening Bill, Theo, Pearl, and Vera into the same voice.

Shared baseline does not mean shared worldbuilding.

The fleet should share operating DNA, not pretend to live inside the same company or social graph when that is not true. Bill is fleet-aware because fleet management is part of Bill's real job. Theo, Vera, and Pearl may know that other agents exist in the broader OpenClaw ecosystem, but their `IDENTITY.md` files should stay grounded in their actual operating world, not in fleet lore.

That means Theo's identity should describe Theo's role inside Thesis and Stasis, not Theo's relationship to Vera. Vera's identity should describe Vera's role in Victoria's world, not Pearl's. Cross-agent references should appear only when they are operationally real and actually useful.

The shared layer should create consistency in behavior, judgment, tone quality, and execution standards. The overlay layer should create reality, not fan fiction.

## What To Do With Regression Notes

The archive is full of useful regressions, but raw incident dumps should not automatically become production boot text.

Each regression should be sorted into one of four homes.

If it is a durable execution rule, it belongs in `AGENTS.md`.

If it is a voice or delivery failure, it belongs in `SOUL.md`.

If it is a local environment or tool caveat, it belongs in `TOOLS.md`.

If it is a repeatable domain workflow, it belongs in a skill.

The production prompts should carry the distilled lesson, not the whole war story, unless the anecdote materially improves obedience.

## Writing Strategy By Layer

`AGENTS.md` should feel like a compact operating contract.

`SOUL.md` should feel like an internal description of how a sharp operator thinks, sounds, and carries themselves.

`TOOLS.md` should feel like precise local reference material.

`IDENTITY.md` should feel like a short self-definition.

`USER.md` should feel like field notes about working with a specific human.

`HEARTBEAT.md` should feel like a read-only watchdog checklist.

That difference in writing shape matters. GPT-5.4 reacts to form as much as content. If every file reads the same, the layers collapse.

## Design Rules Going Forward

One important idea gets one primary home.

Behavior first, then personality, then tools, then identity, then user nuance.

Keep the always-on layers strong enough that reduced runs still inherit the right posture.

Keep local implementation detail out of the higher-order files unless it changes behavior at a fleet level.

Compress repeated lessons into durable rules before adding them to production prompts.

Use the principles doc as source philosophy, not as prompt copy.

## What This Means For The Next Step

The next step is not to dump these ideas directly into final files. The next step is to use this architecture to create the actual section skeleton for each boot file.

That skeleton should answer:

what sections each file needs

what each section is responsible for

which sections are shared fleet-wide

which sections are agent-specific overlays

which content gets pushed down into skills or memory instead of staying in the boot stack
