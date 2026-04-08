Workspace file map (what each file means)
These are the standard files OpenClaw expects inside the workspace:
AGENTS.md
Operating instructions for the agent and how it should use memory.
Loaded at the start of every session.
Good place for rules, priorities, and “how to behave” details.
SOUL.md
Persona, tone, and boundaries.
Loaded every session.
Guide: SOUL.md Personality Guide
USER.md
Who the user is and how to address them.
Loaded every session.
IDENTITY.md
The agent’s name, vibe, and emoji.
Created/updated during the bootstrap ritual.
TOOLS.md
Notes about your local tools and conventions.
Does not control tool availability; it is only guidance.
HEARTBEAT.md
Optional tiny checklist for heartbeat runs.
Keep it short to avoid token burn.
BOOT.md
Optional startup checklist executed on gateway restart when internal hooks are enabled.
Keep it short; use the message tool for outbound sends.
BOOTSTRAP.md
One-time first-run ritual.
Only created for a brand-new workspace.
Delete it after the ritual is complete.
memory/YYYY-MM-DD.md
Daily memory log (one file per day).
Recommended to read today + yesterday on session start.
MEMORY.md (optional)
Curated long-term memory.
Only load in the main, private session (not shared/group contexts).
See Memory for the workflow and automatic memory flush.
skills/ (optional)
Workspace-specific skills.
Highest-precedence skill location for that workspace.
Overrides project agent skills, personal agent skills, managed skills, bundled skills, and skills.load.extraDirs when names collide.
canvas/ (optional)
Canvas UI files for node displays (for example canvas/index.html).
If any bootstrap file is missing, OpenClaw injects a “missing file” marker into the session and continues. Large bootstrap files are truncated when injected; adjust limits with agents.defaults.bootstrapMaxChars (default: 20000) and agents.defaults.bootstrapTotalMaxChars (default: 150000). openclaw setup can recreate missing defaults without overwriting existing files.