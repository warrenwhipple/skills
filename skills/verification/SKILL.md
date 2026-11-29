---
name: verification
description: Show that a change works by running it and recording what was seen, at one of four levels. Use after building a change and before a pull request, or when the user, a brief or another skill asks for verification.
---

# verification

Verification is showing that a change works. Passing tests show that the tests pass. They do not show that the page renders, the command prints the right thing, or the bug is gone, so verification means running the change and looking.

## The level

- **Checks only:** the tests, type checker and linter pass. Nothing is run by hand. This is as far as a change with nothing to run can go, such as a change to documentation.
- **Ran it:** the agent that wrote the change runs it and records what it saw. This is the default.
- **Independent:** an agent that did not write the code runs it and gives the verdict.
- **User-run:** you write the steps and the user runs them. This needs the user present.

Use the level the user or brief named, otherwise "ran it".

## What to run

List what the change claims: each behaviour the spec, issue or request says will now work. Verify each claim where its user would meet it.

- **A web page or other interface:** start the application, go to the page, do the thing. Evidence is a screenshot.
- **A command-line tool:** run the command. Evidence is the command and its output.
- **An API:** send the request. Evidence is the request and the response.
- **A bug fix:** repeat the steps that showed the bug. Evidence is the same steps failing before and working after.
- **A library:** call it from a short script, the way a consumer would.

If the project or the harness has its own way to launch the application, use it.

Running a neighbouring thing is not a pass. Tests against a mock do not show the real service responds, and the page loading does not show the new button works.

## What to record

For each claim: what you ran, what you saw, and a verdict of verified, not verified, or could not tell. Note the commit you ran against. If the code changes afterwards, the evidence is for the old code; run the affected claims again.

Report a failure as a failure. "Done, but not verified" is a different report from "done", and the user needs to know which they have.

When something could not be verified, say what, why, and what would show it.

## Independent

Start a new agent with a fresh context. Give it the list of claims and how to run the project. Leave out your account of the work and your own results, so that it runs the change itself and does not repeat your conclusions.

Its verdict is the one that counts. Passing checks, or an approving comment from a review bot, are not a verdict.

## User-run

Write numbered steps the user can follow without reading the code, each with what they should see. Then wait for their result. If the user is not present, report the steps and say this level was not reached.

## Reporting

Report the level reached, and the record for each claim. If the level reached is lower than the one asked for, say which you reached and why. The pull request carries this as its evidence.
