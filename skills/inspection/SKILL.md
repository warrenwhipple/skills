---
name: inspection
description: Have a fresh agent that did not write the code review a change against what was asked, the repository's standards and correctness, then fix or list what it finds. Use before a pull request opens, or when the user, a brief or another skill asks for an inspection.
---

# inspection

An inspection is a review of a change by an agent that did not write it, done before the pull request opens. The author is too close to the work to see what it got wrong, so the reviewer starts with nothing but the change and what was asked.

You, the agent running this skill, arrange the inspection and deal with what it finds. You do not do the reviewing yourself if you wrote the code.

## 1. Fix what is being inspected

- **The diff.** Everything on the branch since it left its base: `git diff <base>...HEAD`, with three dots so the comparison is against the point where the branch split off. Use the base the user or brief gave. Otherwise use the repository's default branch. Confirm the diff is not empty before going on.
- **What was asked.** A spec or issue file on the branch, an issue the commits refer to, or the request as the user or brief stated it. If there is nothing written, write the request down in a few lines yourself and give the inspector that.
- **The standards.** The files in the repository that say how code should be written there, such as `AGENTS.md`, `CONTRIBUTING.md` or a standards document. If there are none, tell the inspector so and it leaves that heading out.

## 2. Start the inspector

Start a new agent with a fresh context. Where you can choose, use a stronger model than the one that wrote the code, or a different one, because a different reader catches different things. If you have no way to start another agent, say so in your report; a review by the author is not an inspection.

Give it:

- the diff command, and the list of commits
- the paths to what was asked and to the standards files
- the instructions below

Give it nothing about how the work went, what you think of it, or what earlier rounds found. An inspector told what was found before looks at those places and misses new problems.

Instructions for the inspector:

> Review this change. Report under three headings, and keep them separate, since a change can pass one and fail another.
>
> **Asked:** what was asked for and is missing or partial; what the change does that was not asked for; what looks done but is done wrongly. Quote the line of the request for each.
>
> **Standards:** where the change breaks a standard this repository documents. Name the file and the rule. Leave out anything the repository's tooling already enforces.
>
> **Correctness:** where the code would behave wrongly when used: a bug, an unhandled case that will occur, a broken existing behaviour.
>
> Report every finding you have, each with a severity of high, medium or low and the file and line. Do not filter; filtering happens afterwards. If a heading has no findings, say so.

## 3. Deal with the findings

Use the `review-loops-guide` skill here. Without it: each finding is a claim to check against the code, and you leave the loop when rounds stop making the change better.

- Check each finding against the code. Fix the ones that hold.
- For one that does not hold, or that you choose not to fix, keep a line saying why.
- Commit the fixes.
- If the fixes changed the code in more than small ways, run another round with a new inspector, on the whole diff again.

## 4. Report

Say how many rounds ran, what was fixed, and what is still open with the reason for each. Whoever writes the pull request needs the open list.
