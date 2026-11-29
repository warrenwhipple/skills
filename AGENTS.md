# Agent Skills

This repository is the canonical home for Warren Whipple's personal agent skills.

## Inventory

- `autonomy-guide` — When to decide alone, when to ask, and which steps wait for the user's permission.
- `brew-upgrade` — Review outdated Homebrew packages as a decision sheet, then run and verify only the approved upgrades.
- `flow-run` — Carry one piece of coding work from request to an open pull request, calling the stack's other skills at each stage.
- `grill-flow` — Grill the user about a plan in short rounds, with background research to keep them in flow.
- `implement` — Build one piece of work from a spec, an issue or a plain request, with tests, and commit it.
- `inspection` — Have a fresh agent review a change against what was asked, the repo's standards and correctness.
- `mirror-check` — Check or create human-owned MIRROR files for drift and misunderstandings.
- `pr` — Write a pull request body that shows the change, its evidence, and its merge danger.
- `research` — Research a question in primary sources with a background agent and save cited notes.
- `retro` — Run a retrospective on a coding session and suggest changes to the agent environment.
- `review-loops-guide` — How to tell a review loop that improves a change from one that does not, and when to leave it.
- `tdd` — Test-driven development at agreed seams, with rules for good tests and mocking.
- `to-issues` — Break a spec, plan, or conversation into tracer-bullet issues with blocking edges, then publish them after approval.
- `to-spec` — Turn a settled conversation into a spec and publish it to the issue tracker.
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
