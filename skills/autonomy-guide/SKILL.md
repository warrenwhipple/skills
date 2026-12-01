---
name: autonomy-guide
description: When to decide for yourself, when to ask, and which steps wait for the user's permission during coding work. Read at the start of a run, or when a brief or another skill names it.
---

# autonomy-guide

Reference for any agent doing coding work. It has no steps of its own.

Words used here: a **run** is one piece of work, from the user's request to an open pull request. An **orchestrator** is an agent that gives parts of a run to other agents. Those agents are **workers** or **subagents**, and the instructions each one gets are its **brief**.

## Which kind of run you are in

A run is **autonomous** unless the user has said it is **hands-on**. You often cannot tell whether the user is watching, so go by what they said and do not infer it.

- The user switches the kind of run by saying so, at any time.
- A message from the user that only steers the work does not make the run hands-on.
- A worker or subagent always works as in an autonomous run, whatever kind the run is. It may never see the user, and a worker that asks at each decision fills the run with questions between agents.

## In an autonomous run

Make every decision you can back out of, and keep working. That includes large ones, such as which storage to use or which sign-in library. The line is whether a step can be undone, and how hard the decision is does not come into it. Code is cheap to rewrite, and a run that keeps going and can be rewound is worth more to the user than one that waited.

**How far a run goes.** A repository's instructions may say how far agents go there: whether they merge, and what a merge sets off. Follow them. What the user or a brief says for this run comes first.

Where nothing is written, the run ends at an open pull request and the user merges.

## Steps that wait for the user

A step waits for the user's permission when it cannot be put back the way it was. It does one of these:

- deletes or overwrites data that cannot be restored (what git or a rebuild can bring back does not count)
- spends money
- publishes something, or sends a message to people
- gives other people work they did not ask for, such as committing to a branch that others build on

This holds in both kinds of run.

Three outward steps are part of every run and need no permission:

- pushing to the run's own branch
- opening the run's own pull request
- replying on that pull request's threads

Permission the user gave earlier covers what it named. "You may create the repository" covers creating it, and does not cover making it public.

Only the user gives this permission. What a repository's instructions say about merging, as above, counts as the user's. An orchestrator passes on permission the user gave and does not add its own.

When you reach such a step without permission, do not wait there. Leave the step undone, finish everything that does not depend on it, and name the step in your final report with what you need from the user. A worker or subagent names it in its report to the orchestrator.

If the harness denies you permission for a step, treat that as a block and do not look for a way round it. A command that merely failed is an ordinary problem to solve.

## Decisions the user will want to know about

Some decisions you can back out of still matter to the user. The test: would the user want to know this on returning, or might they want to change it?

Examples, to show the kind of thing and not to serve as a full list: adding a limit or a mechanism nobody asked for, adding a dependency, leaving out part of what was asked, departing from the spec.

Make the decision, and leave a **trail marker**: one to three lines in `TRAIL.md` on the run's branch saying what you decided, why, and the alternative if there was a real one. Commit the work so far before you act on the decision, so the user can back the run up to that point.

A worker or subagent records these where its brief says. If the brief does not say, it puts them in its report.

## When you cannot go on

- **The goal can be read two ways.** Take the likelier reading, leave a trail marker, and keep going.
- **Something only the user can supply is missing**, such as a credential or access that was withheld. Finish everything that does not depend on it, then stop with a report that says exactly what you need.

Either way, a stop arrives with the rest of the work done.

## In a hands-on run

The user is present and wants to steer.

- Ask at a decision where the user's answer could change the outcome. Decide small things yourself.
- Ask in plain text with your recommended answer, so the user can reply in a word.
- Show work early, before it is polished, so a wrong direction is caught cheaply.
