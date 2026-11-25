---
name: implement
description: "Implement a piece of work based on a spec or set of issues."
disable-model-invocation: true
---

# implement

Implement the work described by the user in the spec or issues.

If the issue tracker is clear from context or from the user's instructions, use it. If not, ask the user.

If the user passes an issue reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "spec-review" to review the work.

Commit your work to the current branch.
