---
name: pr
description: Write a pull request body that shows the change, the evidence that it works, and the danger of merging it. Use when writing or updating a pull request, or when the user, a brief or another skill asks for one.
---

# pr

Write the pull request body from the template below. Where the project or the user has conventions for pull requests, such as an authorship line or required sections, those come first; fit the template around them.

Use the `human-attention-guide` skill for the layout. Without it: a short summary for the person on top, and the detail below in collapsed sections that are not nested.

```markdown
<a warning, only if one is needed>

## Summary

<one to three sentences, then a diagram, diff sketch or tree>

## Evidence

**Verification:** <checks only | ran it | independent | user-run>

- **Before:** <screenshot, output or failing test run>
  **After:** <screenshot, output or passing test run>

## Merge danger

**Reversible:** <yes or no, and how to undo it>

**Reach:** <what else this could affect>

<collapsed section: Open findings, if any>

<collapsed section: Trail, if the run kept one>
```

Add no introduction, and keep prose brief. Use the project's own words for things, from its glossary if it has one.

## The warning

If review ended with a finding still open on code that touches sign-in, payments or loss of data, say so in one line at the very top.

## Summary

Say what the change does, then show it. Pick the smallest picture that makes the main point clear: pseudocode, a call tree, a component tree, a file tree, a diagram, or a diff sketch. When you need a shape to copy, read [`references/visuals.md`](references/visuals.md).

## Evidence

State the level of verification the change reached. If it is lower than the level asked for, say which was asked for and why it was not reached.

Show before and after.

- For a visual change, a screenshot is the best evidence.
- Otherwise show something that was run: command output, a request and its response, the test that failed before and passes now.

Show what was really seen. If nothing was run, say so in plain words.

## Merge danger

Say whether merging can be undone, and how. A merge is irreversible when it cannot be put back the way it was: it deletes data, runs a migration that cannot be rolled back, publishes something, or changes what other people's work depends on.

Say what else the change could affect: a layout that shifts, a consumer of an interface, behaviour on a phone.

## Open findings and the trail

List findings from review that are still open, each with the reason it was left. If the branch has a `TRAIL.md` at its root, the list of the work's major decisions, copy its items in. Each goes in its own collapsed section.

## Opening it

If you were asked to open the pull request as well as write it, push the branch and open it against the base branch the user or brief named, or the repository's default. The `autonomy-guide` skill says who merges. Without it: the user does.
