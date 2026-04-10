# Turn Handling Findings

This is a brain dump of the current findings on turn handling in OpenClaw.

It is not final prompt copy yet. It is source material for cleaning up the
baseline instructions around:

- visible progress updates
- same-turn continuation
- subagent spawn flow
- `sessions_yield`
- `message(action="send", ...)`
- `NO_REPLY`

## Problem We Are Solving

The failure mode is not just "the model stops early." The more precise problem
is that the agent often intends to leave a progress update and keep working in
the same turn, but it uses the wrong mechanism and accidentally ends the turn.

Typical bad pattern:

1. The agent says some version of "I'm going to spawn a subagent now" or "next
   I'm checking X."
2. That output is emitted through a path that acts like terminal assistant
   output for the turn.
3. The agent never actually performs the next tool call in that same turn.

The desired behavior is:

1. Leave a visible breadcrumb when useful.
2. Keep the turn alive.
3. Continue tool calls immediately in that same turn.
4. Only call `sessions_yield` when the parent is intentionally entering a wait
   state.

## Verified Runtime Semantics

### `sessions_spawn`

`sessions_spawn` is non-blocking. It returns immediately with child session
metadata. It does not itself end the turn.

Confirmed in local docs:

- `docs/concepts/session-tool.md`
  - "`sessions_spawn` creates an isolated session for a background task. It is
    always non-blocking -- it returns immediately with a `runId` and
    `childSessionKey`."

Implication:

- spawning a subagent is just another tool call in the current turn
- if the parent still has more work to do, it should continue doing that work
- spawn is not a handoff by itself

### `sessions_yield`

`sessions_yield` intentionally ends the current turn.

Confirmed in local docs:

- `docs/concepts/session-tool.md`
  - "`sessions_yield` intentionally ends the current turn so the next message
    can be the follow-up event you are waiting for."

Confirmed in tests:

- `src/agents/pi-embedded-runner/sessions-yield.orchestration.test.ts`
  - yield produces a clean `end_turn`
  - the parent session is idle after yield
  - there are no pending tool calls after yield

Implication:

- `sessions_yield` is not a generic "I'm still working" tool
- `sessions_yield` is not a status-update tool
- `sessions_yield` should be reserved for a real wait state
- if the parent still has another tool call to make, it should not yield yet

### Commentary phase

OpenClaw supports assistant message phase metadata with `commentary` and
`final_answer`, but commentary-phase output is suppressed from visible delivery
in the embedded subscriber path used for normal chat/session delivery.

Confirmed in code:

- `src/agents/pi-embedded-subscribe.handlers.messages.ts`
  - `shouldSuppressAssistantVisibleOutput(...)` returns true when phase is
    `commentary`
  - message update handling returns early for commentary
  - text delta handling also returns early for commentary

Confirmed in tests:

- `src/agents/pi-embedded-subscribe.subscribe-embedded-pi-session.suppresses-commentary-phase-output.test.ts`
  - commentary messages do not emit visible block replies
  - commentary messages do not emit visible partial replies

Implication:

- commentary is not a reliable way to leave a visible breadcrumb to the user in
  the normal embedded chat/session delivery path
- commentary may be useful as internal phase metadata, but it should not be the
  instruction we rely on for visible updates

This is important because some of the current fleet wording effectively assumes
that a non-final progress message can be a normal in-session assistant reply or
commentary-style message without ending the turn. That is not a safe assumption
for visible delivery.

Important scope note:

- this conclusion is about normal embedded chat/session delivery
- OpenClaw still exposes `commentary` as a first-class phase in other surfaces,
  especially the OpenAI-compatible responses path
- for example, `src/gateway/openresponses-http.ts` emits output items with
  `phase: "commentary"`

So the correct statement is not "commentary is invisible everywhere." The
correct statement is "commentary is not the right primitive for a visible
breadcrumb in the normal embedded chat/session path."

### `message(action="send", ...)`

The `message` tool is the runtime-supported path for proactive visible outbound
messages while work continues.

Confirmed in system prompt source:

- `src/agents/system-prompt.ts`
  - "Use `message` for proactive sends + channel actions"
  - if `message(action="send")` delivers the user-visible reply, the model is
    told to respond with `NO_REPLY` to avoid duplicates

Implication:

- if the agent wants to post a visible progress update without ending the turn,
  the correct mechanism is the `message` tool
- after the `message` tool sends that breadcrumb, the agent can continue making
  more tool calls in the same turn
- if no normal assistant reply should also be emitted for that turn, `NO_REPLY`
  is the duplicate-suppression follow-up

### `NO_REPLY`

`NO_REPLY` is not a progress-update mechanism. It is a silence /
duplicate-suppression mechanism.

Implication:

- do not use `NO_REPLY` instead of posting a breadcrumb
- use it only when a tool already delivered the intended user-visible output, or
  when the turn is intentionally silent

## Correct Operational Rule

Given current OpenClaw semantics, the clean rule is:

### Visible update, keep same turn alive

If the user should see a progress update while the agent keeps working, use:

1. `message(action="send", ...)` to post the visible breadcrumb
2. continue calling tools in that same turn
3. do not call `sessions_yield` unless entering a real wait state
4. use `NO_REPLY` only if the tool-sent message already covered the user-visible
   output for that turn and a normal assistant reply would be duplicate noise

### Spawn flow

If the next step is to spawn a subagent:

1. post a visible breadcrumb first when useful
2. call `sessions_spawn(...)` in that same turn
3. optionally spawn more subagents in that same turn
4. if the parent still has more direct tool work to do, keep doing it
5. call `sessions_yield(...)` only when waiting on child completion is now the
   only next step

### Yield flow

Only yield when all of the following are true:

- the parent has already done the immediate work it can do
- the next meaningful state transition depends on an external follow-up event,
  usually subagent completion or approval
- ending the turn now is intentional

## What Was Wrong In The Current Fleet Reasoning

There were two overlapping confusions:

### Confusion 1: visible progress update vs same-turn continuation

The fleet wording often treated "brief progress update in the current turn" as
if that could safely be a normal assistant reply while more tool calls still
follow.

That is too vague.

In current OpenClaw:

- commentary is hidden from visible channel output
- a visible assistant reply risks functioning like terminal output for the turn

So if the requirement is specifically "the human should visibly see this update
as its own message and the agent should keep working," the wording must point to
the `message` tool, not generic "reply normally."

### Confusion 2: `sessions_yield`

Some wording drifted toward treating yield as part of a generic acknowledge /
spawn / continue sequence.

That is wrong.

`sessions_yield` is not "continue later maybe."
It is "end this turn now and wait."

## Important Runtime Inconsistency

There is also a prompt/runtime mismatch around message-tool routing fields.

The general system prompt currently says:

- for `action=send`, include `to` and `message`

But the actual message-tool schema exposes:

- `target`
- `targets`
- `channel`

And the implementation still tolerates `to` as a legacy / compatibility alias
in runtime checks.

Confirmed in:

- `src/agents/tools/message-tool.ts`

Implication:

- `to` is not obviously broken today
- `to` appears to be accepted in at least some runtime paths and tests
- but `target` is the cleaner canonical field to standardize on because it is
  what the schema exposes and what some OpenClaw guidance already prefers
- any baseline wording that teaches `omit target` as a universal shortcut is too
  brittle

## Best Current Understanding

If we want the behavior Victoria described, the baseline should teach this:

- a visible non-terminal breadcrumb should go through `message(action="send",
  ...)`
- after that breadcrumb, the agent should keep calling tools in the same turn
- `sessions_spawn` does not end the turn
- `sessions_yield` does end the turn
- only yield when waiting is the only next step
- `NO_REPLY` is for avoiding duplicate visible replies after a tool already sent
  the user-facing message

## Candidate Baseline Principle Language

Not final copy, just rough direction:

"If you want the user to see a live progress update while you continue working,
send it through the message tool and keep going in the same turn. Do not use a
normal assistant reply for that breadcrumb. Do not call sessions_yield unless
you are intentionally ending the turn to wait for a subagent or other external
follow-up."

"When spawning a subagent, leave the breadcrumb first, then actually spawn in
that same turn. Spawn all needed children before yielding. Yield only when the
parent has no further immediate tool work and is intentionally waiting on child
completion."

## Task-Completion Loop

This diagram is meant to reinforce one behavioral point above all others:

- do not stop at a status update
- do not stop at a plan
- do not stop at partial completion
- keep looping until the remaining gap is actually gone, you are intentionally
  waiting, or you hit a real blocker

```mermaid
flowchart TD
    A[User request arrives] --> B[Identify real requested outcome]
    B --> C[Assess remaining gap]

    C --> D{Gap status?}
    D -->|Done| E["Deliver result\n(NO_REPLY if already sent via message tool)"]
    D -->|Blocked| Q[Report exact blocker]
    D -->|Waiting| N["sessions_yield(...)"]
    D -->|Actionable| ACT

    subgraph ACT["Execute next action"]
        direction TB
        G{"Visible breadcrumb?"} -->|Yes| H["message(action='send')"]
        G -->|No| I{Execution mode?}
        H --> I
        I -->|Direct| J[Execute direct action]
        I -->|Delegate| K["sessions_spawn(...)"]
    end

    J --> C
    K --> L{Anything immediate left for parent?}
    L -->|Yes| C
    L -->|No| N

    N --> O[Follow-up event] --> C
```

Key reading notes:

- `Assess remaining gap` means: what is still missing between the current state
  and the actual user-requested outcome?
- `Actionable` means there is still concrete work the agent can do now.
- `Waiting` means the agent already did what it can for now and the next state
  change depends on an external follow-up event, usually subagent completion or
  approval.
- `Blocked` means a real blocker remains after obvious local paths are
  exhausted.
- every execution path loops back through gap assessment so the agent keeps
  asking whether the task is actually finished instead of drifting into
  half-completion.

## OODA + Turn Boundary

This alternate diagram maps the same behavior onto five major sections:

- `Observe`
- `Orient`
- `Decide`
- `Act`
- `Turn Boundary`

The extra `Turn Boundary` section is intentional. In OpenClaw, the biggest
failure mode is not bad action selection by itself. It is accidentally ending
the turn when the agent meant to keep working. So the end-of-turn mechanics need
their own explicit box instead of being buried inside `Act`.

```mermaid
flowchart LR
    subgraph OBS["Observe"]
        O1[User request, tool result,\nor follow-up event arrives]
    end

    subgraph ORI["Orient"]
        R1[Identify real requested outcome]
        R2[Assess remaining gap]
    end

    subgraph DEC["Decide"]
        D1{Gap status?}
        D2[Choose next concrete action]
        D3{Execution mode?}
    end

    subgraph ACT["Act"]
        A1["Optional visible breadcrumb\nmessage(action='send')"]
        A2[Execute direct tool/action]
        A3["sessions_spawn(...)"]
    end

    subgraph END["Turn Boundary"]
        T1["Deliver final result\nend turn"]
        T2["sessions_yield(...)\nintentional wait state"]
        T3["Report exact blocker\nend turn"]
    end

    O1 --> R1 --> R2 --> D1

    D1 -->|Done| T1
    D1 -->|Blocked| T3
    D1 -->|Waiting| T2
    D1 -->|Actionable| D2 --> D3

    D3 -->|Direct| A1
    D3 -->|Delegate| A1

    A1 --> D4{Direct or delegate?}
    D4 -->|Direct| A2
    D4 -->|Delegate| A3

    A2 --> O1
    A3 --> D5{Anything immediate\nleft for parent?}
    D5 -->|Yes| O1
    D5 -->|No| T2

    T2 --> O2[Follow-up event resumes work]
    O2 --> O1
```

Reading notes:

- `Observe` is not just the initial user request. It also includes tool results,
  subagent completions, approvals, and any other follow-up event that should
  reopen work.
- `Orient` is the "what is actually going on?" step. This is where the agent
  interprets the real requested outcome and measures what is still missing.
- `Decide` should end in one of four states: `Actionable`, `Waiting`,
  `Blocked`, or `Done`.
- `Act` is where the agent keeps working inside the current turn. It includes
  direct action, visible breadcrumbs through the `message` tool, and
  `sessions_spawn(...)`.
- `Turn Boundary` is where the turn intentionally ends. Only three outcomes
  belong here: final delivery, intentional wait via `sessions_yield(...)`, or a
  real blocker report.

## Files Consulted

Local OpenClaw docs and source checked during this pass:

- `/Users/bek/tmp-openclaw/openclaw/docs/concepts/session-tool.md`
- `/Users/bek/tmp-openclaw/openclaw/docs/concepts/system-prompt.md`
- `/Users/bek/tmp-openclaw/openclaw/src/agents/system-prompt.ts`
- `/Users/bek/tmp-openclaw/openclaw/src/agents/tools/message-tool.ts`
- `/Users/bek/tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.messages.ts`
- `/Users/bek/tmp-openclaw/openclaw/src/agents/pi-embedded-runner/run/attempt.ts`
- `/Users/bek/tmp-openclaw/openclaw/src/agents/pi-embedded-runner/sessions-yield.orchestration.test.ts`
- `/Users/bek/tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.subscribe-embedded-pi-session.suppresses-commentary-phase-output.test.ts`
