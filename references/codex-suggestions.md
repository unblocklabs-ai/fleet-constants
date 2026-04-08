• As of April 7, 2026, the best legitimate material is now officially split between OpenAI docs, the OpenAI Cookbook, and a small number of OpenAI GitHub repos. If GPT-5.4 is leaving work unfinished, the highest-signal official fix is not
  “make it smarter” but “make done explicit”: define completion criteria, persistence rules, dependency checks, and a verification pass, and if you use the Responses API, preserve phase and prefer previous_response_id for long-running/tool-
  heavy flows.

  Best Reads

  - GPT-5.4 latest model guide (https://developers.openai.com/api/docs/guides/latest-model): official model/runtime guidance, including phase, previous_response_id, verbosity, reasoning, tools.
  - Prompt guidance for GPT-5.4 (https://developers.openai.com/api/docs/guides/prompt-guidance): the single best official page for your exact problem.
  - Reasoning models guide (https://developers.openai.com/api/docs/guides/reasoning): good for how to prompt reasoning-capable GPT-5 models.
  - Using tools (https://developers.openai.com/api/docs/guides/tools): important because agentic behavior often fails at tool routing, not language generation.
  - Prompting overview (https://developers.openai.com/api/docs/guides/prompting): good baseline for role separation and prompt organization.
  - Prompt optimizer (https://developers.openai.com/api/docs/guides/prompt-optimizer): official way to iterate prompts with graders, not guesswork.
  - Evaluate agent workflows (https://developers.openai.com/api/docs/guides/agent-evals): trace grading + datasets for catching “stopped too early” regressions.
  - Building resilient prompts using an evaluation flywheel (https://developers.openai.com/cookbook/examples/evaluation/building_resilient_prompts_using_an_evaluation_flywheel): probably the best practical cookbook for production prompt it
    eration.
  - Prompt Personalities (https://developers.openai.com/cookbook/examples/gpt-5/prompt_personalities): best official resource for tone, voice, and personality shaping.
  - GPT-5 prompting guide (https://developers.openai.com/cookbook/examples/gpt-5/gpt-5_prompting_guide): broader GPT-5-family cookbook with agentic persistence patterns.
  - openai/openai-cookbook (https://github.com/openai/openai-cookbook): the main repo for official examples and notebooks.
  - openai/evals (https://github.com/openai/evals): useful if you want to benchmark prompt changes systematically.

  What Actually Fixes “It Leaves Tasks On The Table”

  - OpenAI’s GPT-5.4 prompt guide says the model is strongest when prompts specify “output contract, tool-use expectations, and completion criteria,” and it explicitly recommends tool_persistence_rules, dependency_checks,
    completeness_contract, and verification_loop for long-horizon tasks.
  - The guide also says to treat reasoning effort as a last-mile knob. Before turning reasoning up, first add persistence, completeness, and verification.
  - For long-running/tool-heavy agents, phase matters. OpenAI says dropped or missing phase can make intermediate commentary look like the final answer.
  - If you use reasoning.effort: "none", OpenAI specifically recommends prompting it to briefly outline its steps before answering.

  A strong default block, adapted from the official guidance, is:

  <default_follow_through_policy>
  - If the user's intent is clear and the next step is reversible and low-risk, proceed without asking.
  - Ask only if the next step is irreversible, has external side effects, or requires missing sensitive info / a choice that materially changes outcomes.
  </default_follow_through_policy>

  <tool_persistence_rules>
  - Use tools whenever they materially improve correctness, completeness, or grounding.
  - Do not stop early if another tool call is likely to materially improve the result.
  - Keep going until the task is complete and verification passes.
  - If a lookup returns empty or partial results, retry with a different strategy.
  </tool_persistence_rules>

  <dependency_checks>
  - Resolve prerequisite lookups before dependent actions.
  - Do not skip prerequisite work just because the end state seems obvious.
  </dependency_checks>

  <completeness_contract>
  - Treat the task as incomplete until every requested deliverable is done or explicitly marked [blocked].
  - Keep an internal checklist of requested items and confirm coverage before finalizing.
  </completeness_contract>

  <verification_loop>
  - Before finalizing, check correctness, grounding, formatting, and safety.
  </verification_loop>

  Tone / Voice / Personality

  - Official GPT-5.4 guidance says the model has “strong personality and tone adherence, with less drift over long answers.”
  - The key pattern is: persistent personality in the system/developer instructions, per-response writing controls in the current task prompt.
  - OpenAI’s GPT-5.4 guidance recommends separating:
      - personality: default tone, verbosity, decision style across the session
      - writing controls: channel, emotional register, formatting, and length for this response
  - The Prompt Personalities cookbook makes the same point more practically: personality should control how the model responds, not what task logic it follows.

  A good personality block looks like:

  <personality_and_writing_controls>
  - Persona: direct, pragmatic, high-agency assistant
  - Channel: assistant reply
  - Emotional register: calm and confident, not chatty
  - Formatting: prose first; use bullets only when they improve clarity
  - Length: 3-8 sentences unless the user asks for depth
  - Default follow-through: proceed on clear, low-risk next steps
  </personality_and_writing_controls>

  The highest-signal personality cookbook profiles for your use case are:

  - Efficient: best for code generation, developer tools, background agents, batch automation.
  - Fact-Based: best for debugging, evals, reviews, risk analysis.