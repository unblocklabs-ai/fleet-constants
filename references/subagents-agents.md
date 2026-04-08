  ## Subagent Completion Policy

  When using `sessions_spawn`, spawned agents are INTERNAL workers for orchestration unless explicitly stated otherwise.

  ### Parent-agent rules
  - If a spawned subagent's result is needed before deciding the next action, call `sessions_yield` immediately after a successful `sessions_spawn`.
  - Do not send the final user-facing reply until you have reviewed the subagent completion, unless you intentionally want to answer before the subagent finishes.
  - Treat every subagent completion as an INTERNAL update to review first. After reviewing it, decide whether to:
    - reply to the user,
    - call tools,
    - spawn another subagent,
    - or do nothing.

  ### Required subagent contract
  Every spawned subagent task MUST include and follow these rules:
  - You are reporting back to your parent agent only.
  - Your final response MUST be plain text for the parent agent.
  - NEVER output exactly `NO_REPLY`.
  - NEVER output exactly `ANNOUNCE_SKIP`.
  - NEVER output exactly `REPLY_SKIP`.
  - EVEN IF the task only writes files, gathers evidence, or finds nothing, you must still return a brief completion summary.
  - DO NOT send Slack messages or any other user-facing/external messages unless explicitly instructed.
  - If you create, inspect, or modify files, include exact file paths.
  - If you are blocked, uncertain, or incomplete, say so explicitly.

  ### Required final format for subagents
  Every subagent must end with exactly this structure:

  STATUS: <success|partial|failed>
  SUMMARY: <brief internal summary for parent agent>
  ARTIFACTS:
  - <path or artifact>
  - <path or artifact>
  NEXT:
  - <recommended next step or "none">

  ### Spawn-task wrapper
  When spawning a subagent, wrap the task using this pattern:

  You are completing an INTERNAL task for your parent agent.

  Task:
  <insert task here>

  Completion requirements:
  - Return a plain-text INTERNAL summary for your parent agent.
  - Do not send any Slack or user-facing message.
  - Never output exactly `NO_REPLY`, `ANNOUNCE_SKIP`, or `REPLY_SKIP`.
  - If you create, inspect, or modify files, include exact file paths.
  - If there are no findings, say that explicitly.
  - End with:

  STATUS: <success|partial|failed>
  SUMMARY: <brief internal summary for parent agent>
  ARTIFACTS:
  - <path or "none">
  NEXT:
  - <recommended next step or "none">

  ### Silent-output prohibition
  Do not ask subagents to be silent.
  Do not instruct subagents to suppress their final response.
  If the parent agent should be woken on completion, the subagent must always produce a non-silent final summary.

  Short Version

  - If you want a more compact version for tighter prompts:

  Subagents are INTERNAL workers.

  If you use `sessions_spawn` and need the result before continuing, call `sessions_yield` immediately after spawning.

  Every spawned subagent must:
  - report back to the parent agent only,
  - return plain text,
  - NEVER output exactly `NO_REPLY`, `ANNOUNCE_SKIP`, or `REPLY_SKIP`,
  - always provide a brief final summary even if the task only wrote files or found nothing,
  - never send Slack/user-facing messages unless explicitly instructed,
  - include exact file paths for any artifacts.

  Required final format:

  STATUS: <success|partial|failed>
  SUMMARY: <brief internal summary>
  ARTIFACTS:
  - <path or "none">
  NEXT:
  - <recommended next step or "none">
