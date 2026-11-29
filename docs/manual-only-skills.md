# Manual-only skills

Skills in this repo are open for agents to invoke by default, because an orchestrator tells workers and subagents which skills to use. A manual-only skill is one that should run only when the user asks for it by name.

How to decide, and the setting each harness needs, are in the `writing-for-agents` skill: see "Who can invoke it" in [`skills/writing-for-agents/references/skills.md`](../skills/writing-for-agents/references/skills.md). That file travels with the skill when it is installed elsewhere, so the instructions live there and are not repeated here.

## What this means for the repo

- `skills/<name>/SKILL.md` stays the one source for each skill.
- `agents/openai.yaml` is allowed in a skill folder as the Codex setting. It is the one exception to the core skill layout.
- `disable-model-invocation` is not part of the Agent Skills specification. Claude Code and Codex accept it. Stricter validators and the upload to claude.ai reject fields outside the specification, so a manual-only skill will need handling when cloud packaging is taken up.
- After a harness upgrade, run each manual-only skill by name in that harness. Explicit invocation has broken in some Codex versions.
- Cursor and OpenCode are not current targets. Cursor has honoured `disable-model-invocation` in the past; that was last checked in July 2026.

Harness facts here were checked on 2026-11-29 against Claude Code 2.1.332 and Codex 0.172.0.
