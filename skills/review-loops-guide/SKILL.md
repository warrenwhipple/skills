---
name: review-loops-guide
description: How to tell a review loop that is improving a change from one that is not, and when to leave it. Read when fixing findings from an inspection, failing checks or review comments, or when a brief or another skill names it.
---

# review-loops-guide

Reference for any agent that is going round a loop of findings and fixes. It has no steps of its own.

A change can be looped on by three things:

- **An inspection:** a review by a fresh agent before the pull request opens.
- **Checks:** automated tests, lint and types in continuous integration, which report pass or fail.
- **Review:** comments from bots or people on the pull request.

A repository may have none, some or all of the last two. Find out what exists, and do not wait on something that may not be there.

## What a loop is for

The purpose of every round is a better change. A round that does not make the change better costs time and can make it worse, so a loop that is not getting closer is worse than stopping.

Two failures are known:

- **Drift:** fixes pull the work away from what was asked, toward building something nobody asked for.
- **Repetition:** rounds repeat work. One round reverses the last, reviewer and author argue without progress, or the findings shrink to matters of taste.

## Each finding is a claim

Check a finding against the code before acting on it, whoever raised it. Fix it when it holds. When it does not hold, say why in a line and move on.

A fix that would add something nobody asked for, such as a new limit or a new mechanism, is a decision the user will want to know about. Follow the `autonomy-guide` skill for it.

## When to leave

Leave the loop when you see drift or repetition, whether that is after the second round or the fifth.

After about three rounds, write one line saying why another round is worth it: as a trail marker if the run keeps a trail, otherwise in your report. Writing it is a prompt to look for the two failures. It is not a limit on rounds.

When you leave with findings still open:

- Say in the pull request, or in your report if there is none yet, that you stopped and why, and list what is open. Stopping is not approval.
- If an open finding touches sign-in, payments or loss of data, put a warning at the top of the pull request where the user cannot miss it.

## Checks

Getting the checks to pass is a real goal. A small fix that exists only to turn a check green is fine. Changing or removing the check to make it pass is not, unless the check itself is wrong, and then say so.
