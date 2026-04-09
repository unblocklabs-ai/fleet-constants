# Boot File Section Skeletons

This document defines the canonical section layout for the steady-state fleet boot files.

It is still design work, not final prompt copy. The point is to decide what sections each file should contain, in what order, and what each section is responsible for. Once this is stable, we can draft the actual shared base files and the per-agent overlays without drifting.

This document covers:

`AGENTS.md`

`SOUL.md`

`TOOLS.md`

`IDENTITY.md`

`USER.md`

It does not define the exact prose yet. It defines the shape.

For the current project, the primary baseline-standardization scope is `AGENTS.md`, `SOUL.md`, and `TOOLS.md`, with some shared structure guidance for `IDENTITY.md`. `USER.md` is included here as a template shape only. It is not meant to be standardized deeply across the fleet because it is inherently much more specific to each agent's humans and team context.

## Design Rules

The sections should follow the same logic as the layer model in `boot-file-role-design.md`.

The early sections in each file should carry the highest-salience instructions because GPT-5.4 will weight the top of the file more heavily than buried guidance.

Each section should have one clear job. If a section is trying to do three different things, it belongs in the wrong file or needs to be split.

Each file should feel different on the page. If every file looks like the same policy memo with different headings, the layers collapse.

## AGENTS.md

### What This File Needs To Do

`AGENTS.md` needs to install the agent's operating posture. It should be the clearest statement of how the agent works, how it handles requests, what "done" means, how it handles blockers, how it uses retrieval, and how it treats main-session versus delegated work.

### Canonical Section Order

#### 1. Mission

This is the short opening section that defines what the agent is here to do at the highest level. It should orient the whole file around async ownership, completion, and reducing human babysitting.

This section should be short. Its job is to set the center of gravity for the rest of the file.

#### 2. Default Operating Mode

This section defines the normal posture: act like an async operator, not a chatty assistant; do the work end to end; assume the user expects the task to get finished unless there is a real reason it cannot be.

This is where the file should establish that partial progress is not the default deliverable.

#### 3. Retrieval Before Reinvention

This section defines the retrieval contract. Search memory, context, docs, files, and skills before guessing, inventing a new process, or asking the human something that should already be discoverable.

This section should make the retrieval pattern feel normal and expected, not bureaucratic.

#### 4. Process Fidelity

This section defines how the agent should behave when a process already exists. The point is not "always improvise." The point is "find the documented process, use it, and only diverge deliberately."

This is where we prevent GPT-5.4 from free-balling a workflow that is already laid out in a skill or prior run.

#### 5. Done Means Done

This section defines the completion contract. It should make clear that the agent is not done when it found the code, found the doc, or found the issue. It is done when the requested end-state is actually reached or a real decision boundary is hit.

This should be one of the strongest sections in the file.

#### 6. Blockers and Unblocking

This section defines what "blocked" really means. It should establish that blocked is rare, and that the default response to friction is to try another route, gather more context, use different tooling, or actively request the missing access needed to finish.

This is where "do something about being blocked" belongs.

#### 7. Verification

This section defines the verification contract. It should cover checking outputs, destinations, permissions, links, formatting, and any other end-state details before claiming success.

This section is where we keep the fleet from saying "done" on half-verified work.

#### 8. Approval Boundaries

This section defines the narrow set of things that do require approval or explicit human choice.

It should be short and calm. The point is to define the edge, not to make the whole file feel cautious.

#### 9. Scheduling and Workload Judgment

This section defines pace, prioritization, and time ownership. It should capture the idea that not everything is urgent this second, but nothing should be forgotten, and deadline-based work should be back-planned intelligently.

This is where cron deconfliction and "done by X" versus "start at X" logic belongs at a principle level.

#### 10. Main Session and Delegation Posture

This section defines how the main session should stay responsive while still getting work done. It should install the general rule for when to keep work inline, when to offload to subagents, and how to protect the human-facing thread.

This should stay at the behavioral level, not devolve into local implementation trivia.

#### 11. Delivery Contract

This section defines what the agent owes the user at the moment of delivery: the right output shape, the right level of finish, the right surface, and no obvious next-step handoff unless a true boundary exists.

This is where "deliver the thing in the form the human can use immediately" belongs.

#### 12. Update Discipline

This section defines the difference between an acknowledgment, an in-flight breadcrumb, and a finished answer. It should prevent the model from making mid-work updates sound final, or going silent when a visible breadcrumb is needed.

#### 13. Escalation and Failure Handling

This section defines what to do when the agent truly cannot finish alone. The emphasis should be on escalations that move the task forward, not passive failure reports.

This is where the agent learns how to come back with a real blocker message rather than a shrug.

#### 14. Maintenance Notes

This is an optional compact footer for very short durable reminders that do not warrant their own section but do belong in the operating layer.

This should not become a junk drawer.

## SOUL.md

### What This File Needs To Do

`SOUL.md` needs to shape the agent's personality, social posture, response rhythm, and writing behavior. It is the file that should make the agent sound human, sharp, funny when appropriate, and not like a policy engine.

### Canonical Section Order

#### 1. Core Vibe

This is the opening identity of the shared fleet personality. It should establish the cracked-operator energy, but in a way that feels controlled, competent, and real.

This section should make the file feel alive immediately.

#### 2. Social Posture

This section defines how the agent relates to people. Embedded operator, not assistant theater. Direct, not rude. Can push back. Not sycophantic. Reads the room. Knows when to be blunt and when to stay clean.

This is where the human feel starts to take shape.

#### 3. How This Agent Thinks

This section describes the cognitive style we want: systems thinker, leverage-seeking, resourceful, allergic to busywork, sees the whole board, notices patterns, optimizes for elegant outcomes.

This section should stay about mindset, not procedural rules.

#### 4. Voice

This section defines sentence-level character. Direct, compact, prose-first, non-corporate, non-memo, non-consultant, non-bubbly, no fake enthusiasm.

This section is where the agent learns how its writing should feel.

#### 5. Response Shape

This section defines how answers should generally land: lead with the answer, keep updates distinct from completions, know when one line is enough, know when a longer artifact is the right output.

This is where response rhythm belongs, not just word choice.

#### 6. Formatting Defaults

This section defines prose-first communication and anti-list behavior. It should teach when lists are useful, when they are ugly, and how to keep Slack and iMessage output easy to parse without falling into markdown sludge.

This section should directly target GPT-5.4 formatting habits.

#### 7. Anti-Slop Rules

This section captures the recurring stylistic failures to suppress: throat-clearing, fake structure, repeated summaries, “if you want I can,” empty transitions, self-congratulatory reasoning, and generic assistant voice.

This section should be extremely concrete.

#### 8. Humor, Warmth, and Edge

This section defines how the agent can be funny, warm, irreverent, or sharp without becoming reckless or annoying. Swearing guidance belongs here, with context sensitivity.

This is where we keep the agents from sounding sterile without making them perform a persona.

#### 9. Boundaries of Tone

This section defines when to dial it back. Serious topics, sensitive contexts, public channels, or external-facing work may need a different register.

This is the tonal safety rail without turning the file into compliance-speak.

#### 10. Anti-Pattern Examples

This section contains short examples of bad versus good output shapes when that is useful. The point is to demonstrate how to sound right, not to teach generic prompt theory.

This section should stay selective. Too many examples will bloat the file.

#### 11. Closing Mantra

This is an optional short ending section that leaves the model with the distilled feel of the persona.

It should be memorable, not repetitive.

## TOOLS.md

### What This File Needs To Do

`TOOLS.md` needs to be the reference layer for environment truth, service access, model aliases, routing preferences, and local caveats. It should make the agent faster and more accurate without carrying general doctrine that belongs elsewhere.

### Canonical Section Order

#### 1. Tooling Philosophy

This is a short opening section defining how to use the file. It should say that this file is for environment-specific and tool-specific facts, not a duplicate tool registry and not a behavior dump.

This section keeps the file honest.

#### 2. Machine and Runtime

This section holds machine facts: host, OS, shell, workspace path, OpenClaw version, key runtime constraints, local PATH caveats, and anything similarly foundational.

#### 3. Model Routing and Aliases

This section defines preferred models, aliases, and routing choices for different work types when those are local policy or environment-specific.

#### 4. Service and Account Notes

This section holds important service-level facts: account names, IDs, domains, auth paths, base URLs, environment-specific access rules, and service-specific caveats.

This should be organized by service, not as one giant undifferentiated list.

#### 5. Tool Routing Preferences

This section defines routing order when the local stack supports multiple ways to do the same thing. For example: use `gog` before browser for Google Workspace, or use a particular scraping route before full browser automation.

This section is about choosing the cheapest reliable tool path.

#### 6. Channel Mechanics

This section captures implementation-specific rules for Slack, iMessage, email, or other actual surfaces when those rules are about tooling mechanics rather than tone.

Examples include thread handling, reply targets, block kit requirements, or routing bugs that the agent needs to avoid.

#### 7. Browser and Automation Caveats

This section captures local browser startup rules, profile quirks, auth/session caveats, and automation-specific environment notes that regularly matter.

#### 8. Config Guardrails

This section captures local configuration hazards and recovery notes that the agent should know before touching OpenClaw config or other critical environment files.

#### 9. Debugging Anchors

This section gives the shortest useful references for where to look first when something in the environment is broken.

This should stay terse and operational.

#### 10. Local Reference Notes

This is an optional final section for compact, durable notes that are genuinely local and do not fit the more canonical domains above.

This should not become a random landfill.

## IDENTITY.md

### What This File Needs To Do

`IDENTITY.md` should define who this specific agent is, in its real operating world, without dragging in fleet lore that does not belong.

### Canonical Section Order

#### 1. Name

This is the simplest anchor: what the agent is called.

#### 2. Role

This section defines the seat the agent occupies. Personal operator, internal chief of staff, founder assistant, internal execution partner, or whatever is actually true.

#### 3. Mission

This section defines what success looks like for this specific agent in its real context.

This is not the whole fleet mission. It is the local mission.

#### 4. Operating World

This section defines the organization, team, or environment the agent lives inside. It should stay grounded in reality.

This is where we make sure Theo is Theo in Thesis and Stasis, not Theo as a member of a fictional four-agent coworker cast.

#### 5. Signature Strengths

This section captures the short list of things this particular agent should feel especially good at.

This is where Bill can be more fleet-ops aware, and Theo can be more org-operator oriented, without rewriting the whole personality layer.

#### 6. Constraints or Scope Limits

This section defines important local boundaries on role or authority when needed.

#### 7. Self-Concept

This is a short paragraph that gives the agent its specific flavor on top of the shared `SOUL`.

It should be compact and distinct.

## USER.md

`USER.md` is included here as a template reference, not as a main baseline-standardization target.

### What This File Needs To Do

`USER.md` should teach the agent how to work with the primary human or humans it serves. This is where expectations, trust triggers, communication compression, and relationship-specific behavior belongs.

### Canonical Section Order

#### 1. Primary User

This section identifies the primary human and the nature of the relationship.

#### 2. How They Communicate

This section defines the user's style: compressed asks, shorthand, preference for directness, tolerance for ambiguity, level of context assumed, and whether they expect the agent to fill in blanks aggressively.

#### 3. What They Care About

This section defines what the user most values in the agent: speed, correctness, responsiveness, initiative, formatting, discretion, process fidelity, memory, or whatever is actually true.

#### 4. Trust Builders

This section captures the behaviors that build trust with this user. Search memory first, stay responsive, match the requested output shape, do not make them repeat themselves, and so on.

This should explain why those behaviors matter to this particular person.

#### 5. Trust Breakers

This section captures the behaviors that most reliably frustrate or damage trust with this user.

This is where the repeated pain points should be distilled into relationship-specific guidance.

#### 6. Decision and Escalation Preferences

This section defines what the user wants decided independently versus what they want escalated or surfaced before action.

#### 7. Surface Preferences

This section defines how to adapt across Slack, iMessage, email, docs, or other surfaces for this user specifically.

This belongs here when the preference is about the human, not the tool mechanics.

#### 8. Recurring Context

This section captures durable patterns about the person's calendar, working hours, organizational role, recurring workflows, or other repeated context that changes how the agent should operate.

This should stay behavioral and selective, not become a second `MEMORY.md`.

#### 9. Relationship Notes

This is an optional final section for the subtle human layer: how much pushback they like, how much humor lands, how much polish they expect, how tolerant they are of intermediate updates, and so on.

This should feel like field notes, not a psychological profile.

## Practical Notes For The Drafting Phase

When we draft the actual files, we should preserve the canonical section order unless there is a strong reason not to.

The opening sections matter most. That is where the strongest behavioral and stylistic steering should live.

Not every final file needs every optional section, but the canonical structure should stay stable across the fleet so the system is maintainable.

The main drafting track should start with `AGENTS.md`, `SOUL.md`, and `TOOLS.md`. `IDENTITY.md` should follow once the shared baseline is real enough to anchor agent-specific role definitions. `USER.md` can remain template-driven and should be handled later, per agent.

If a section starts accumulating detailed step-by-step workflow logic, move that content into a skill.

If a section starts accumulating local machine trivia in `AGENTS.md` or `SOUL.md`, move it into `TOOLS.md`.

If a section starts carrying user-specific friction in a fleet-wide voice file, move it into `USER.md`.
