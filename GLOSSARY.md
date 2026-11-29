# Flow stack

The flow stack is the coding skill stack in this repository. Its name comes from its aim: keep the user in flow by bringing them only the decisions that need them. These are the words the stack uses for its own concepts. Skills and guides use these words and do not repeat the definitions.

Status: first pass, in progress.

## Language

**Run**:
One piece of work carried from the user's request to an open pull request. A run has one branch and one **Trail**. Its full name is a flow run, after the `flow-run` skill that carries it; plain "run" is the everyday word.
_Avoid_: session, task, job

**Autonomous run**:
A **Run** in which the agent makes the reversible decisions itself and asks the user only before an irreversible step.
_Avoid_: auto, AFK, yolo, unattended

**Hands-on run**:
A **Run** in which the user stays involved, answers questions and steers as the work goes.
_Avoid_: interactive, attended, human in the loop, HITL

**Trail**:
The short list of a **Run**'s major moves, made of **Trail markers** and kept in `TRAIL.md` on the run's branch. A person can read it in a minute.
_Avoid_: decision log, journal, changelog, breadcrumbs

**Trail marker**:
One item in the **Trail**: a major decision, surprise, change of plan or workaround, written in one to three lines. Say "marker" when the context is clear.
_Avoid_: checkpoint, waypoint, milestone, breadcrumb, trail entry, log entry

**Orchestrator**:
The agent that leads a **Run** and delegates parts of it to **Workers** or **Subagents**.
_Avoid_: coordinator (Orca's word, used only for Orca's commands), lead, controller

**Worker**:
An Orca worker: a separate, supervised agent that the **Orchestrator** starts through Orca and that reports back.
_Avoid_: implementation agent, background agent

**Subagent**:
An agent started inside the harness's own session, in Claude Code's and Codex's meaning.
_Avoid_: sub-agent, thread

**Spec**:
The document that says what a **Run** is to build.
_Avoid_: plan, PRD, design

**Brief**:
The instructions an **Orchestrator** gives to a **Worker** or **Subagent**.
_Avoid_: prompt, handoff

**Verification**:
The act of showing that a change works. It reaches one of four levels: checks only, ran it, independent, or user-run.
_Avoid_: validation, proof

**Evidence**:
What the pull request shows of the **Verification**: a screenshot, command output, or a request and its response.
_Avoid_: proof, demo

**Checks**:
Automated checks only: tests, lint, types and continuous integration. Nothing a person or agent does by hand is a check.

**Inspection**:
The stack's own review of a **Run**'s work before the pull request opens, done by a fresh agent that did not write the code. Plain "review" means whichever other kind the context shows: a bot's or a person's.
_Avoid_: self-review, audit, spec review

**Finding**:
One problem raised by an **Inspection** or a review.

**Shepherding**:
Looking after an open pull request until it is ready for the user to merge.
_Avoid_: babysitting, stewarding

**Issue**:
A unit of work in an issue tracker, in the meaning GitHub and Linear share. A **Spec** may be split into issues.
_Avoid_: ticket

**Irreversible**:
A step is irreversible when it cannot be put back the way it was: it deletes data that cannot be restored, spends money, publishes or sends something to people, or gives other people work they did not ask for. Its opposite is reversible. The word applies to a step in a **Run** and to merging a pull request alike.
_Avoid_: one-way door, two-way door, destructive

**Guide**:
A small skill that holds reference material several skills need. Other skills call it by name, and it has no steps of its own. Always name it with its subject: "the autonomy guide". Its skill name ends in `-guide`, as in `autonomy-guide`, so the name alone shows it is reference to read. Reference material that one skill alone needs is not a guide; it lives in that skill's `references/` folder.

When it does not matter whether an agent is a **Worker** or a **Subagent**, name it by its job: implementer, reviewer.

## Borrowed engineering words

These keep their standard meaning in software engineering. The stack does not redefine them. They name ways of approaching work, in planning and in building alike.

- **Vertical slice**: a narrow piece of work that goes through every layer and works on its own. It describes how to cut an **Issue**; it is not another name for one.
- **Tracer bullet**: a thin end-to-end build that is kept and grown.
- **Spike**: a short throwaway experiment that answers one question.
- **Prototype**: a throwaway build that explores an idea.

## Stages

The stages of a **Run** have plain names and are not terms: planning (grilling, the spec, splitting into issues), building, checking (verification and inspection), and landing (the pull request and shepherding). Avoid "front end" and "back end" for these, because they mean the browser side and the server side of the code being worked on.

## Other tools' words

These words belong to another tool. The stack uses them only in that tool's meaning.

- **Orca**: Run (capitalised), Task, Dispatch, worker, coordinator, handoff, gate.
- **Claude Code and Codex**: session, subagent, checkpoint, plan, effort, task, and "mode" in any sense.
- **GitHub**: runner, the machine that runs continuous integration. The stack has no "runner" of its own.

## Flagged ambiguities

- "Run" is also Orca's word for a coordinator's container of Tasks. A **Run** orchestrated through Orca normally uses one Orca Run, so the two nearly coincide. Write "Orca Run" when the difference matters.
- Orca's `--spec` flag takes what the stack calls a **Brief**, not a **Spec**.
- "Worker" follows Orca's meaning and "subagent" follows the harnesses' meaning. Codex also has a built-in subagent role named `worker`, which is not an Orca worker.
- **Shepherding** does much the same job as Claude Code's `/steward` command. `/steward` can only be typed by the user in Claude Code, so a run cannot call it, and it works toward a merge. Shepherding is the stack's own skill, works in any harness, and stops at ready.
- "Autonomous" is not Claude Code's auto mode. Auto mode is about permission prompts. An **Autonomous run** is about who makes decisions.
