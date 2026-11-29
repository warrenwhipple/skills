# Writing AGENTS.md and CLAUDE.md

What applies when the document is a repo's or a user's standing instruction file, on top of this skill's `SKILL.md`.

These files are loaded into every session, whatever the work. A line here is paid for on every piece of work, so the test for every line applies with full force.

## What goes in

Write down what the agent cannot find by reading the repo:

- Conventions that the code does not show.
- Commands that are not discoverable, or that have a trap.
- Decisions and their reasons, where the agent would otherwise undo them.
- Where to find things that are not where one would look.

Leave out what the repo already says, what the agent does by default, and any account of how the project got here.

## One file for both harnesses

Codex reads `AGENTS.md` and ignores `CLAUDE.md`. Keep `AGENTS.md` as the real file and make `CLAUDE.md` a link to it.

Claude Code can fall back to `AGENTS.md` when no `CLAUDE.md` exists, but that fallback has been unreliable in practice. The link works in every version.

## Rules kept in other files

A rule in a separate file is read only if the agent opens that file, and agents seldom open a file just because it is listed. Next to each link, say the situation in which to read it: "Read `docs/migrations.md` before changing the database schema."

A rule that must hold on every piece of work belongs in `AGENTS.md` itself, or better, in a check.

## Rules that must always hold

A sentence in this file is a request. For a rule whose breach is costly, use something the harness enforces: a hook, a permission setting, a test in the build. Keep the sentence as well if the agent needs to know why the check exists.

## Nested files

Codex reads every `AGENTS.md` from the repo root down to the folder it was started in, up to 32 KiB in total (checked 2026-11-29, Codex 0.172.0). Put a rule for one part of the repo in that folder's file, so sessions elsewhere do not carry it.
