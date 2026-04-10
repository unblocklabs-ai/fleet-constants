# Turn-Tailored Prompt Design

This document is for designing how the fleet should reason about turn state and
turn boundaries inside OpenClaw.

It is not final prompt copy. It is a design note for translating runtime
mechanics into cleaner behavioral instructions.

## Why This Exists

The recurring fleet failure mode is not just "partial completion" in the
abstract. It is that agents keep choosing the wrong output path for the state
they are in.

They often mean:

- leave a visible breadcrumb
- keep working in the same turn
- maybe delegate
- only wait if there is nothing else to do

But in practice they drift into:

- terminal assistant replies
- vague "next I will" language
- premature yield
- accidental turn end

So the prompt design needs to teach two things at once:

1. the conceptual state of the turn
2. the exact mechanical action that matches that state

## Core Abstraction

The cleanest top-level model is:

- `Actionable`
- `Done`
- `Not currently actionable`

The last category then splits into:

- `Waiting`
- `Blocked`

That gives us a tighter decision model than treating every branch as equally
primary.

## State Definitions

### Actionable

There is still concrete work the agent can do now.

This is the default execution state. If the turn is actionable, the agent
should keep working in the same turn.

Examples:

- read the file
- run the search
- patch the code
- verify the output
- spawn the worker
- send the visible breadcrumb

### Done

The requested outcome is fully delivered, not just advanced.

Done means:

- the meaningful gap is gone
- the deliverable exists in usable form
- verification is handled or clearly bounded
- no obvious in-scope follow-through remains

### Not Currently Actionable

The agent cannot take another useful concrete step right now.

This splits into two subtypes.

#### Waiting

This is a normal, expected orchestration state.

The agent already did what it can for now, and the next state change depends on
an external follow-up event.

Examples:

- waiting on subagent completion
- waiting on approval
- waiting on a scheduled follow-up event

#### Blocked

This is an exceptional failure state.

The agent exhausted obvious local paths and still cannot proceed without a real
missing dependency, permission, or clarification that materially changes the
approach.

Examples:

- missing credential with no retrieval path
- ambiguous request that changes the whole approach
- external failure with no alternate route

## Why Waiting And Blocked Should Not Collapse Completely

They are similar at one level because both are "not currently actionable."

But they should still remain distinct in the prompt design because the correct
mechanical action is different:

- `Waiting` normally maps to `sessions_yield(...)`
- `Blocked` normally maps to a user-visible blocker report

So the hierarchy should be:

- top level: `Actionable`, `Done`, `Not currently actionable`
- subtype under `Not currently actionable`: `Waiting` or `Blocked`

## Mechanical Mapping

The prompt design should explicitly map state to OpenClaw mechanism.

### If Actionable

Keep working in the same turn.

If a visible non-terminal update is useful:

- use `message(action="send", ...)`
- then continue calling tools in that same turn

If delegation is the next action:

- optionally leave a visible breadcrumb first
- call `sessions_spawn(...)` in the same turn
- if the parent still has immediate work, keep going
- only call `sessions_yield(...)` if waiting is now the only next step

### If Waiting

Use `sessions_yield(...)`.

This is an intentional turn handoff, not a status update.

### If Blocked

Return the exact blocker.

Do not hide the blocker behind "still working" language. Do not yield when the
real issue is that the agent needs user-visible escalation.

### If Done

Deliver the final result.

If the user-visible result was already sent with `message(action="send", ...)`,
end with `NO_REPLY` to avoid duplication.

## Design Principle

The prompt should repeatedly reinforce this rule:

If the turn is still actionable, do not end it.

That is the main concept.

The mechanics then support it:

- visible breadcrumb without ending the turn -> `message(action="send", ...)`
- delegation without ending the turn -> `sessions_spawn(...)`
- intentional wait -> `sessions_yield(...)`
- duplicate suppression after tool-delivered final output -> `NO_REPLY`

## Candidate Prompt Framing

Not final copy, just framing direction.

"At every step, classify the turn state:

- `Actionable`: there is still concrete work you can do now. Keep working in the same turn.
- `Done`: the requested outcome is fully delivered. Send the final result.
- `Not currently actionable`: split this into `Waiting` or `Blocked`.
  - `Waiting`: the next state change depends on an external follow-up event. Use `sessions_yield(...)`.
  - `Blocked`: a real blocker remains after obvious local paths are exhausted. Report the exact blocker."

"Do not use a normal assistant reply for a non-terminal breadcrumb. If the user
should see a live progress update while work continues, use
`message(action="send", ...)` and then keep working in the same turn."

"If delegation is the next action, spawn in the same turn. Yield only when the
parent has nothing else immediate to do and is intentionally waiting on child
completion."