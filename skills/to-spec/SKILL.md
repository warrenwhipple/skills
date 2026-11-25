---
name: to-spec
description: Turn the current conversation into a spec and publish it to the issue tracker, synthesizing decisions already made without a new interview.
disable-model-invocation: true
---

# to-spec

Turn the current conversation and your understanding of the codebase into a spec. Do NOT interview the user; synthesize what you already know.

The spec records decisions the user already made. It is not the place to make new ones. If the spec states something the user never said, that is a defect.

## Issue tracker and labels

If the issue tracker and its triage labels are clear from context or from the user's instructions, use those. If not, ask the user before publishing.

Do not apply a label that marks the spec as ready for an agent to implement. The spec is an input for splitting work into issues, not a work order, and agents that pick up work by label would try to build the whole spec at once. Apply other labels only when the user's instructions call for them.

If the user wants local files instead of a tracker, use the folder and naming they give. If they give none, ask; suggest one folder per feature holding `spec.md`, with the issues from a later split beside it.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. If the repo already has a glossary or architecture decision records (ADRs), use the glossary's terms and respect any ADR in the area you're touching. Do not create either.

2. Sketch the seams at which the feature will be tested. Prefer existing seams to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better; the ideal number is one.

   Check with the user that these seams match their expectations.

3. Write the spec using the template below, then publish it to the issue tracker.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

For a refactor or other architectural change with no real user-facing behavior, keep this section short or omit it, and put the weight on the implementation and testing decisions instead. Do not invent stories nobody asked for.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
