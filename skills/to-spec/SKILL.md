---
name: to-spec
description: Write a spec for a piece of work from the conversation, the request and the codebase, recording decisions already made. Use when the user, a brief or another skill asks for a spec.
---

# to-spec

Write the spec: the document that says what a piece of work is to build. Write it from what is already known, without a new interview: the conversation, the request or brief, and the codebase.

A spec records decisions. Mark whose each one is. A decision the user made is stated plainly. A decision you made to fill a gap is marked "(agent's choice)", so the user can find and change it. A spec that passes off your choice as the user's is wrong.

Use the `autonomy-guide` skill for which gaps you fill yourself.

## Where it goes

- If the user, the brief or the repository's instructions name an issue tracker or a folder for specs, use that.
- Otherwise write it to `.flow-run/spec.md` on the current branch. A file needs no setup, and other agents read it by path.

Publishing to an issue tracker puts the spec in front of other people. Do it when the user asked for it or the repository's instructions say specs go there.

If the tracker uses a label that tells agents an issue is ready to build, leave it off. A spec is the input for splitting work, and an agent that picks up work by label would try to build all of it at once.

## Writing it

1. Read the code the work touches, if you have not. Use the terms in the repository's glossary and respect its recorded architecture decisions, where it has them.
2. Decide where the work will be tested: the outer interfaces through which its behaviour can be observed. Choose existing ones over new ones, and as few as will do. In a hands-on run, show these to the user before writing the rest, since they shape the whole build.
3. Write the spec with the sections below. Size it to the work: a short spec for a small change is a few lines under each heading, and a section with nothing to say is left out.

## Sections

- **Problem:** what is wrong or missing, as the user of the software meets it.
- **Solution:** what will be true when the work is done, as that user meets it.
- **Behaviour:** the things the software will do, as a numbered list a tester could check one by one. For a refactor with no change in behaviour, say what must stay the same.
- **Decisions:** how it will be built where that is settled: modules, interfaces, data shapes, contracts with other systems. Each with its reason.
- **Testing:** where the work is tested, and existing tests of the same kind to follow.
- **Out of scope:** what this work will not do, where a reader might expect it.

Describe modules and interfaces by name and role. Leave out file paths and code, which go out of date as soon as building starts. The exception is a snippet that states a decision more exactly than prose can, such as a schema or a type; include only the part that carries the decision.
