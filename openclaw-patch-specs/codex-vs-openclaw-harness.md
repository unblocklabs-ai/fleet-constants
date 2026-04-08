  What Codex Is Actually Doing

  - It has a real distinction between interim progress text and final-answer text. MessagePhase explicitly models Commentary vs FinalAnswer, and the docs describe commentary as mid-turn text where more tool calls or assistant output may st
    ill follow. Source: models.rs (https://github.com/openai/codex/blob/main/codex-rs/protocol/src/models.rs), app-server README (https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md).
  - It streams turn state, not just plain assistant text. The protocol has turn/start, turn/steer, item/started, item/completed, item/agentMessage/delta, item/plan/delta, command output deltas, and turn/completed. That means the UI/client
    can treat progress as progress instead of accidentally treating every assistant message as terminal. Source: app-server README (https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md), ServerNotification.json
    (https://github.com/openai/codex/blob/main/codex-rs/app-server-protocol/schema/json/ServerNotification.json).
  - It supports same-turn continuation explicitly. turn/steer lets the harness add more input to an already-running turn instead of forcing a fresh user turn or stopping at the first answer. That is a big reason it feels like “the agent ke
    eps working.” Source: app-server README (https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md).
  - The core loop is designed to keep going when tool output implies more work. In try_run_sampling_request, tool calls and other follow-up-producing outputs set needs_follow_up = true, and when the response completes it also checks sess.h
    as_pending_input() before deciding the turn is done. Source: codex.rs (https://github.com/openai/codex/blob/main/codex-rs/core/src/codex.rs), stream_events_utils.rs
    (https://github.com/openai/codex/blob/main/codex-rs/core/src/stream_events_utils.rs).
  - Tool calls automatically reopen the loop. handle_output_item_done marks tool calls as requiring follow-up, queues the tool future, records the output, and feeds the result back into the conversation state. That is harness behavior, not
    just “a good prompt.” Source: stream_events_utils.rs (https://github.com/openai/codex/blob/main/codex-rs/core/src/stream_events_utils.rs).
  - Commentary is treated specially around continuation. In the main loop, assistant Commentary and reasoning output can preempt for mailbox mail and continue the turn, while final-answer text is treated as the answer boundary. That separa
    tion is exactly the kind of thing most simpler harnesses lack. Source: codex.rs (https://github.com/openai/codex/blob/main/codex-rs/core/src/codex.rs), inferred from the preempt_for_mailbox_mail and needs_follow_up handling there.
  - It has explicit mailbox/sub-agent continuation semantics. The tests show things like steered_input_reopens_mailbox_delivery_for_current_turn and tool_calls_reopen_mailbox_delivery_for_current_turn, which means internal agent updates can
    keep the same turn alive. Source: codex_tests.rs (https://github.com/openai/codex/blob/main/codex-rs/core/src/codex_tests.rs).
  - Prompt construction is structured, not just one giant blob. The Prompt object has separate base_instructions, personality, tools, and parallel_tool_calls; config also carries user_instructions, developer_instructions, and switches for
    permissions/apps/environment injection. Source: client_common.rs (https://github.com/openai/codex/blob/main/codex-rs/core/src/client_common.rs), config/mod.rs (https://github.com/openai/codex/blob/main/codex-rs/core/src/config/mod.rs).
  - Workspace AGENTS.md is loaded into the prompt automatically. Codex walks from project root to cwd, concatenates discovered AGENTS.md files, and injects them as user instructions. Source: project_doc.rs
    (https://github.com/openai/codex/blob/main/codex-rs/core/src/project_doc.rs).
  - The harness also injects environment and permission context in a standardized way. The tests confirm prompts include things like <permissions instructions>, # AGENTS.md instructions for ..., and <environment_context>, in a fixed order
    relative to history and new user input. Source: client.rs (https://github.com/openai/codex/blob/main/codex-rs/core/tests/suite/client.rs), context_snapshot.rs
    (https://github.com/openai/codex/blob/main/codex-rs/core/tests/common/context_snapshot.rs).
  - Personality is a first-class config/input concept. It is not just “tell the model to sound nice”; there is a dedicated personality field plus a personality_spec_message developer-message path. Source: config/mod.rs
    (https://github.com/openai/codex/blob/main/codex-rs/core/src/config/mod.rs), models.rs (https://github.com/openai/codex/blob/main/codex-rs/protocol/src/models.rs).

  What This Means

  - The “keeps going until done” feeling is mostly harness architecture, not just a better prompt.
  - The biggest Codex advantages are:
      - phased output (commentary vs final)
      - streaming item lifecycle events
      - explicit same-turn steering
      - a loop that treats tool output as a reason to continue
      - injected AGENTS/environment/permissions context
      - a hard answer boundary that is different from progress narration

  The public repo also makes one subtle thing clear: the root AGENTS.md (https://github.com/openai/codex/blob/main/AGENTS.md) in the repo is mostly contributor guidance for people editing Codex itself. It is not the whole live harness. The
  runtime behavior comes from the protocol plus injected prompt layers plus loop logic.

  If you want, next I can turn this into a concrete comparison checklist for OpenClaw:

  1. prompt assembly,
  2. turn protocol,
  3. delta/event streaming,
  4. tool follow-up loop,
  5. commentary/final separation,
  6. same-turn steering,
  7. completion criteria.



• Yes. I reviewed the local OpenClaw copy, and the comparison is pretty clear: OpenClaw is strong on prompt assembly and run serialization, but Codex is stronger on turn semantics.

  Bottom Line

  Codex feels more persistent mainly because its protocol and loop treat “still working” as a first-class state. OpenClaw is closer to “start a serialized run, stream some events, then finalize on lifecycle end.” That is a real
  architectural difference, not just prompt quality.

  OpenClaw does have good agent infrastructure. It is not a weak harness. But the specific Codex behavior you like comes from a tighter coupling of:

  - phased output,
  - same-turn continuation,
  - tool-follow-up reopening,
  - and a hard distinction between interim commentary and terminal answer.

  What OpenClaw Does

  OpenClaw’s own docs describe the agent loop as “a single, serialized run per session,” with agent + agent.wait, lifecycle streams, and finalization keyed off lifecycle end/error. See tmp-openclaw/openclaw/docs/concepts/agent-loop.md:14
  and tmp-openclaw/openclaw/docs/concepts/agent-loop.md:25 and tmp-openclaw/openclaw/docs/concepts/agent-loop.md:147.

  Its core runner really does serialize via a session lane plus optional global lane in tmp-openclaw/openclaw/src/agents/pi-embedded-runner/run.ts:150 and tmp-openclaw/openclaw/src/agents/pi-embedded-runner/run.ts:164.

  Its prompt system is actually quite capable. OpenClaw owns the full system prompt, supports provider-specific prompt contributions, before_prompt_build, before_agent_reply, and injects AGENTS.md, SOUL.md, TOOLS.md, USER.md, and more every
  turn. See tmp-openclaw/openclaw/docs/concepts/system-prompt.md:11 and tmp-openclaw/openclaw/docs/concepts/system-prompt.md:18 and tmp-openclaw/openclaw/docs/concepts/system-prompt.md:93.

  So prompt-side, OpenClaw is not primitive. If your agent stops early, the bottleneck is probably not “it lacks prompt injection.”

  Where It Differs From Codex

  The biggest gap is that OpenClaw carries commentary metadata, but its main subscriber suppresses commentary-phase visible output. In tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.messages.ts:71 it decides commentary
  should be suppressed, and in tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.messages.ts:207 and tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.messages.ts:291 it returns early for commentary-phase
  updates. That is a major UX difference from Codex.

  OpenClaw also explicitly says there is “no true token-delta streaming to channel messages today”; channel streaming is block messages or preview-message edits, not a dedicated commentary channel. See tmp-openclaw/openclaw/docs/concepts/
  streaming.md:12 and tmp-openclaw/openclaw/docs/concepts/streaming.md:17.

  It does support steering, but it is session-level steering and follow-up queueing, not the same thing as Codex’s first-class same-turn protocol. The docs expose sessions.steer in tmp-openclaw/openclaw/docs/gateway/protocol.md:341, and the
  runner can inject text into an active session with queueEmbeddedPiMessage(...) in tmp-openclaw/openclaw/src/auto-reply/reply/agent-runner.ts:217. That is useful, but it is still more “interrupt or enqueue another run” than “the turn stays
  alive until the system decides the work is truly done.”

  OpenClaw finalization is lifecycle-driven. handleAgentEnd emits lifecycle end or error in tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.lifecycle.ts:22 and tmp-openclaw/openclaw/src/agents/pi-embedded-
  subscribe.handlers.lifecycle.ts:38, and the docs say chat final is emitted on lifecycle end/error in tmp-openclaw/openclaw/docs/concepts/agent-loop.md:145. Codex, by contrast, treats commentary and final answer as different message phases
  inside the turn protocol itself.

  There is one nuance: OpenClaw’s OpenAI-compatible Responses surface does expose phase: "commentary" versus phase: "final_answer" in tmp-openclaw/openclaw/src/gateway/openresponses-http.ts:726 and tmp-openclaw/openclaw/src/gateway/
  openresponses-http.ts:766. So the concept exists. But in the main embedded subscriber path, commentary is still intentionally hidden from visible assistant output, which is why the runtime feels less like Codex.

  Practical Conclusion

  My read is:

  - Codex advantage: protocol/runtime semantics.
  - OpenClaw strength: prompt assembly, hooks, session control, plugin surface.
  - Your “it leaves tasks on the table” problem is mostly harness behavior, not mostly model quality.

  The single most important difference is this:
  Codex uses commentary as part of the live turn contract.
  OpenClaw mostly treats commentary as metadata while still finalizing runs around lifecycle boundaries.

  If you want, next I can turn this into a concrete retrofit plan for OpenClaw:



  The highest-value path is to fix runtime completion semantics first, then improve progress UX, then tighten prompt behavior. I would not start with update_plan, and I would not start with making chat surfaces noisier.

  Code Changes

  1. Add a real completion gate before terminal finalization.
     Right now OpenClaw is too lifecycle-driven: once the run hits lifecycle end/error, chat finalization follows. That is the wrong control point for Codex-like persistence. Add a post-attempt completion check in tmp-openclaw/openclaw/src/
     agents/pi-embedded-runner/run.ts that asks, in effect: “did we actually finish the requested work, or did we only describe next steps?” If not complete, inject an act-now retry steer and continue the same run. This should be the first
     change because it directly targets the “now you should do X” failure.
  2. Generalize the existing planning-only retry into a broader “unfinished work” retry.
     OpenClaw already has a narrow version of this in tmp-openclaw/openclaw/src/agents/pi-embedded-runner/run/incomplete-turn.ts and tmp-openclaw/openclaw/src/agents/pi-embedded-runner/run.ts:1483. Expand it from “assistant only wrote a
     plan” to “assistant stopped while obvious requested deliverables remain.” This should catch cases like partial execution, skipped substeps, “you should now…”, and analysis-without-action.
  3. Reopen after tool results when requested work remains.
     Codex feels better because tool results naturally reopen the turn. OpenClaw should add a runtime rule in tmp-openclaw/openclaw/src/agents/pi-embedded-runner/run.ts that treats successful tool output as intermediate evidence, not as a
     reason to wrap up. After each tool completion, check whether another concrete action is implied by the original request or current checklist. If yes, keep going unless blocked.
  4. Introduce a harness-level completion checklist separate from update_plan.
     update_plan should help, but it should not be the only source of truth because the model may skip it or leave it stale. Add an internal checklist object for explicit deliverables, blocked items, and verification state. This belongs in
     the runner/orchestration path, not just the prompt. update_plan can project that state to the UI, but the harness should own completion.
  5. Make update_plan stateful enough to matter.
     The current tool in tmp-openclaw/openclaw/src/agents/tools/update-plan-tool.ts only validates shape and returns "Plan updated." It should persist plan state for the active run/session and make that state visible to the runtime. I would
     not make “unfinished plan step” a hard blocker by itself, but I would use it as a strong signal in the completion gate. Also emit plan updates consistently through tmp-openclaw/openclaw/src/infra/agent-events.ts so UIs can render
     progress cleanly.
  6. Add a chat-safe progress surface instead of exposing raw commentary.
     Do not simply unsuppress commentary in tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.messages.ts. That would spam Slack and Telegram. Instead, add one mutable progress artifact per run: a preview message, progress
     card, or reaction/status lane that can show “working”, current step, waiting on approval, verifying, done. Keep durable assistant messages minimal.
  7. Separate “visible final answer” from “run still active”.
     OpenClaw currently leans on lifecycle end/error in tmp-openclaw/openclaw/src/agents/pi-embedded-subscribe.handlers.lifecycle.ts. Add an intermediate runtime state like awaiting_followthrough or post_tool_verification so the system can
     remain active after an apparently coherent assistant reply when the work is not actually complete.
  8. Only after the above, tune the prompt and plan guidance.
     The prompt in tmp-openclaw/openclaw/src/agents/system-prompt.ts already includes decent update_plan instructions. That is not the main bottleneck. Prompt changes will help once the harness stops rewarding early closure.
