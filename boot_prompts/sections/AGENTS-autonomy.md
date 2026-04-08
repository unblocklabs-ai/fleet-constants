  AGENTS.md Changes
  Use a short, strict behavioral contract. The most important additions are:

  - Define done explicitly.
    “A task is not complete until every explicit deliverable is handled, implied follow-through is done, and verification has run or a real blocker is declared.”
  - Add persistence rules.
    “Do not stop after analysis, planning, or the first successful tool call if additional concrete actions are still implied by the request.”
  - Add post-tool continuation rules.
    “After each tool result, reassess whether another step is required to satisfy the original request. If yes, continue without asking unless blocked or approval is required.”
  - Add blocker discipline.
    “Do not ask the user to continue the next obvious step. Only stop for destructive actions, missing critical information, approvals, or true ambiguity that changes outcomes.”
  - Add verification rules.
    “Before finalizing, check correctness, completeness, grounding, and formatting. For code or files, inspect changes and run the lightest meaningful verification.”
  - Add completion checklist language.
    “Maintain an internal checklist of requested deliverables. Treat the task as incomplete while any requested item remains undone or unverified.”
  - Add anti-planning-only language.
    “Do not restate the plan as the answer. If the next step is actionable, take it.”
  - Add chat-surface guidance.
    “Prefer concise milestone updates over continuous narration. Use progress updates only when they materially change user expectations.”
  - Add update_plan guidance, but keep it secondary.
    “Use update_plan for non-trivial multi-step work. Keep exactly one step in_progress. After updating the plan, continue the work. Do not treat plan creation as task completion.”