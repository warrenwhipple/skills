---
name: implement
description: Build one piece of work from a spec, an issue or a plain request, with tests, and commit it to the current branch. Use when the user, a brief or another skill asks to implement something.
---

# implement

Build the work you were given: a spec, an issue, or a request in plain words. This skill covers the building. Planning before it and review after it belong to other skills, and it does not assume either has happened.

Use the `autonomy-guide` skill for when to decide alone and when a step waits for the user.

## Before building

- If you were given an issue reference, fetch the issue and state its title, so a wrong match shows at once.
- Read what was asked and settle what done looks like: the behaviour that must exist at the end. If it can be read two ways, the `autonomy-guide` says what to do.
- Look at how the nearby code does similar things, and follow it. In a repository with no code yet, the first code becomes the pattern, so choose it with care.

## Building

Build what was asked and no more. Tests, error handling and the like that the request implies are part of what was asked. An improvement nobody asked for makes the change harder to review and may not be wanted. Note it in your report so the user can ask for it.

Build so the change can be run and seen to work. You will run it yourself at the end, and a change built with that in mind comes out easier to verify.

Write tests with the change. Use the `testing-guide` skill. Without it: test the behaviour a user of the code relies on, through the same entry points they use, and write each test so that it fails if the behaviour breaks. Writing the test first is allowed and not required.

Run the type checker and the tests for the files you touch as you go, and the full test suite once at the end. A failure found early is cheap to trace.

## Finishing

1. The full test suite, the type checker and the linter pass. If one was failing before you started, say so and leave it.
2. Run the change and look at the result: the page, the command's output, the response to a request. If the change has nothing to run, say so.
3. Commit to the current branch. Leave opening a pull request to whoever asked for the work, unless they asked you to open it.
4. Report: what you built, what you ran and what you saw, the decisions you made, and anything that did not go as the spec or brief said.
