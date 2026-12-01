---
name: to-issues
description: Split a spec, a plan or a conversation into issues that can each be built and checked alone, with the order they depend on. Use when the user, a brief or another skill asks to split work into issues.
---

# to-issues

Split the work into issues. Each issue is a **vertical slice**: a narrow piece that goes through every layer it needs (data, logic, interface, tests) and can be shown working by itself. Each issue names the issues that must be finished before it can start.

Reason for slicing this way: a slice that works alone can be verified alone, and an agent given one issue does not need the others in its context.

## Gather

Work from what is already in context. If you were given a reference, such as a spec path or an issue number, read it in full with its comments. Read the code the work touches, if you have not, and use the terms in the repository's glossary where it has one.

Look for a change to the existing code that would make the new work easier, and make that the first issue.

## Draft the slices

- Each slice is a complete path through the layers, and something can be seen or checked when it is done. A slice with no answer to "what can be seen?" is a layer, not a slice; rework it.
- Each slice fits in one agent's context.
- Choose fewer, meaningful slices over many tiny ones. If the whole change fits in one agent's context, say so and do not split.
- Give each slice the issues that block it. A slice with none can start at once.
- Cut for what can be shown working, not for what can be built at the same time. A chain of issues built one after another is fine: agents finish in hours, and nobody is staffing a team. Cut for parallel work when the user asks for speed.

**A change that cannot be sliced.** Some mechanical changes, such as renaming a column or retyping a shared symbol, break every caller at once, so no slice of them works alone. Sequence these in three stages. First add the new form beside the old, so nothing breaks. Then move callers over in batches, one issue per batch, each blocked by the first. Last, remove the old form, in an issue blocked by every batch.

## Check the breakdown

List the issues, each with its title, what blocks it, and what can be seen when it is done.

- In a hands-on run, show the list to the user and ask whether the size and the order are right. Change it until they agree, then write the issues.
- In an autonomous run, write the issues, and leave a trail marker with the list if the run keeps a trail.

## Write the issues

Write them in order, blockers first, so each can refer to the ones before it.

- **As files**, which is the default: one file per issue in `.flow-run/issues/`, beside the spec if there is one, named `<NN>-<slug>.md` and numbered from `01`.
- **In an issue tracker**, when the user, the brief or the repository's instructions name one: one issue per slice. Use the tracker's own blocking link where it has one, and check the installed command-line tool's help for it before assuming it is missing. Otherwise list the blockers in the body. If the source was an issue, make each new one its child where the tracker allows, and leave the parent unchanged.

Creating issues in a tracker gives other people something to look at. Do it when the user asked for it or the repository's instructions say issues go there.

If the tracker uses a label that tells agents an issue is ready to build, add it only when the user asks.

Each issue has:

- **What to build:** the behaviour this issue makes work, as the user of the software meets it.
- **Shown by:** what can be seen or checked when it is done.
- **Done when:** a short checklist.
- **Blocked by:** the issues that must finish first, or "nothing". Leave this out where the tracker's own links carry it.

Leave out file paths and code, which go out of date as soon as building starts, except a snippet that states a decision more exactly than prose can.
