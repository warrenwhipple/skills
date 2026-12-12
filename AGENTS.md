# Agent Skills

This repository is the canonical home for Warren Whipple's personal agent skills.

## Inventory

The flow stack is the coding skills: `flow-run` and the skills and guides it calls, plus `grill-flow`, `research`, `retro` and `writing-for-agents`. `brew-upgrade`, `mirror-check` and `yt-md` are separate.

- `autonomy-guide` — When to decide alone, when to ask, and which steps wait for the user's permission.
- `brew-upgrade` — Review outdated Homebrew packages as a decision sheet, then run and verify only the approved upgrades.
- `flow-run` — Carry one piece of coding work from request to an open pull request, calling the stack's other skills at each stage.
- `grill-flow` — Grill the user about a plan in short rounds that let them think before the agent suggests, with background research to keep them in flow.
- `human-attention-guide` — How to lay out text a person reads: a short summary on top, the detail folded away below.
- `implement` — Build one piece of work from a spec, an issue or a plain request, with tests, and commit it.
- `inspection` — Have a fresh agent review a change against what was asked, the repo's standards and correctness.
- `mirror-check` — Check or create human-owned MIRROR files for drift and misunderstandings.
- `pr` — Write a pull request body that shows the change, its evidence, and its merge danger.
- `research` — Research a question in primary sources with a background agent and save cited notes.
- `retro` — Review a finished session or run and suggest changes to the agent's skills, instructions, checks and tools.
- `review-loops-guide` — How to tell a review loop that improves a change from one that does not, and when to leave it.
- `shepherding` — Look after an open pull request until it is ready for the user to merge.
- `testing-guide` — How to write tests worth keeping, what to mock, and what never to do to make a test pass.
- `to-issues` — Split a spec, plan or conversation into issues that can each be built and checked alone.
- `to-spec` — Write a spec from the conversation, the request and the codebase, recording decisions already made.
- `verification` — Show that a change works by running it and recording what was seen, at one of four levels.
- `writing-for-agents` — How to write lasting instructions for agents: skills, AGENTS.md and CLAUDE.md, and guides.
- `yt-md` — Capture YouTube transcripts as Markdown with temporary safe-ingestion data.

## Conventions

- Keep skills directly under `skills/<name>/`; do not add category subfolders.
- Use the core Agent Skills structure: `SKILL.md` plus optional `scripts/`, `references/`, and `assets/`; allow only the harness metadata documented below as an exception.
- Keep `name` equal to the kebab-case folder name.
- Make `description` say what the skill is for and when to use it, main use first, within the 1,024 characters the specification allows.
- Keep in `SKILL.md` what every use of the skill needs; move what only some uses need into `references/`.
- Follow the `writing-for-agents` skill when writing or editing a skill or this file.
- Leave skills open for agents to invoke. See [`docs/manual-only-skills.md`](docs/manual-only-skills.md) for the few that should run only when the user asks.

## Installation

- Install skills per project repo or at the user level, following [`docs/installing-skills.md`](docs/installing-skills.md). See [ADR 0003](docs/adr/0003-install-by-guide.md).
- Keep docs and skills free of machine-specific paths and local folder layouts.
- This repo's committed `.agents/skills -> ../skills` and `.claude/skills -> ../skills` links expose its own skills while working here: Codex reads the first, Claude Code the second.
- Cowork and ChatGPT Work require cloud/plugin packaging. That packaging is deferred.
