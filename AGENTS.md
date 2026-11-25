# Agent Skills

This repository is the canonical home for Warren Whipple's personal agent skills.

## Inventory

- `brew-upgrade` — Review outdated Homebrew packages as a decision sheet, then run and verify only the approved upgrades.
- `grill-flow` — Grill the user about a plan in short rounds, with background research to keep them in flow.
- `implement` — Build one spec or issue in the current session, test-first, then review and commit.
- `implement-spec` — Build a whole spec from its issues in parallel on one integration branch.
- `mirror-check` — Check or create human-owned MIRROR files for drift and misunderstandings.
- `pr` — Write a pull request body that shows the change, its evidence, and its merge danger.
- `research` — Research a question in primary sources with a background agent and save cited notes.
- `retro` — Run a retrospective on a coding session and suggest changes to the agent environment.
- `spec-review` — Review a diff on two separate axes: repo standards and the originating spec or issue.
- `tdd` — Test-driven development at agreed seams, with rules for good tests and mocking.
- `to-issues` — Break a spec, plan, or conversation into tracer-bullet issues with blocking edges, then publish them after approval.
- `to-spec` — Turn a settled conversation into a spec and publish it to the issue tracker.
- `writing-for-agents` — Style guide for skills, AGENTS.md, and other documents agents read.
- `yt-md` — Capture YouTube transcripts as Markdown with temporary safe-ingestion data.

## Conventions

- Keep skills directly under `skills/<name>/`; do not add category subfolders.
- Use the core Agent Skills structure: `SKILL.md` plus optional `scripts/`, `references/`, and `assets/`; allow only the harness metadata documented below as an exception.
- Keep `name` equal to the kebab-case folder name.
- Make `description` say what the skill does and when it should trigger, within about 1024 bytes.
- Keep each `SKILL.md` body below 500 lines; move overflow into `references/`.
- See [`docs/manual-only-skills.md`](docs/manual-only-skills.md) when a skill must load only after explicit human invocation; it documents the supported harness metadata.

## Installation

- Install skills per project repo or at the user level, following [`docs/installing-skills.md`](docs/installing-skills.md). See [ADR 0003](docs/adr/0003-install-by-guide.md).
- Keep docs and skills free of machine-specific paths and local folder layouts.
- This repo's committed `.agents/skills -> ../skills` link exposes its own skills while working here.
- Cowork and ChatGPT Work require cloud/plugin packaging. That packaging is deferred.
