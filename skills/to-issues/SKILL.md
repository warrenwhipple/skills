---
name: to-issues
description: Break a spec, plan, or the current conversation into tracer-bullet issues, each declaring the issues that block it, and publish them to the issue tracker after the user approves the breakdown.
disable-model-invocation: true
---

# to-issues

Break a spec, plan, or conversation into a set of **issues**: tracer-bullet vertical slices, each declaring the issues that **block** it.

## Issue tracker and labels

If the issue tracker and its triage labels are clear from context or from the user's instructions, use those. If not, ask the user before publishing.

Apply labels only when the user's instructions call for them. Do not add a label that marks an issue as ready for an agent unless the user asks for it.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL), fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. If the repo already has a glossary or architecture decision records (ADRs), use the glossary's terms in issue titles and descriptions, and respect any ADR in the area you're touching. Do not create either.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** issues.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first
- Prefer fewer, meaningful slices to many atomic ones. If the whole change fits in one context window, say so and suggest skipping the split.

</vertical-slice-rules>

Give each issue its **blocking edges**: the other issues that must complete before it can start. An issue with no blockers can start immediately.

Write acceptance criteria that can fail. For each criterion, name the observation that would show it false, and check that it is false before any work on this issue starts. Drop or rewrite a criterion that is already true, that only another issue's work can satisfy, or that merely restates the request.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own issue blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in an issue blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify issue; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each issue, show:

- **Title**: short descriptive name
- **Blocked by**: which other issues (if any) must complete first
- **Demo**: what the user can see or check when this issue is done; behavior, not a layer

An issue with no answer for **Demo** is a horizontal slice; rework it before presenting.

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each issue only depend on issues that genuinely gate it?
- Should any issues be merged or split further?

Iterate until the user approves the breakdown. Publish nothing before approval.

### 5. Publish the issues

Publish the approved issues in dependency order, blockers first, so each issue's blocking edges can reference real identifiers.

- **An issue tracker (GitHub Issues, GitLab, Linear, and so on):** publish one issue per slice. Use the tracker's native blocking relationship where it has one; otherwise add a "Blocked by" section to the issue body. GitHub Issues has native blocking ("blocked by") and sub-issues; check the installed `gh` for the flags instead of assuming they are missing. If the source was an existing issue, make each new issue its child or sub-issue where the tracker supports that; otherwise reference the parent in the body.
- **Local files:** use the folder the user gives. If they give none, ask; suggest a folder per feature, beside the spec if there is one. Write one file per issue, never a single combined file, named `<NN>-<slug>.md` and numbered from `01` in dependency order, using the local template below.

Do NOT close or modify any parent issue.

<issue-template>

## Parent

A reference to the parent issue (if the source was an existing issue; otherwise omit this section).

## What to build

The end-to-end behavior this issue makes work, from the user's perspective, not a layer-by-layer implementation list.

## Demo

What the user can see or check when this issue is done.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking issue, or "None (can start immediately)". Omit this section when blockers were set as native links.

</issue-template>

<local-issue-template>

# <NN>: <Issue title>

**What to build:** the end-to-end behavior this issue makes work, from the user's perspective.

**Demo:** what the user can see or check when this issue is done.

**Blocked by:** the numbers and titles of the issues that gate this one, or "None (can start immediately)".

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
