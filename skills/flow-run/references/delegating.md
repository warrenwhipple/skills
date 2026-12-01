# Delegating part of a run

What applies when a run hands work to another agent, on top of `SKILL.md`.

The agent leading the run is the **orchestrator**. It can hand work to a **worker**, a separate supervised agent started through Orca, or to a **subagent**, started inside its own harness session. The instructions it gives are the **brief**.

When Orca workers are used, Orca's `orchestration` skill governs the commands. This file governs what goes through them.

Orca starts workers only in repositories it knows. A repository the run has just created is not one of them, so add it before starting the first worker in it: `orca repo add --path <path>`. Check `orca repo --help` if the command has changed.

Delegate long work in a hands-on run too. The orchestrator then stays quick to answer the user while the work goes on in the background.

## How the work is run

For each brief, choose three things on purpose: the model, the effort level, and whether the work gets its own worktree. These set the cost, the speed and the quality of the result.

Do not pass on your own model and effort. The user often talks to a top model at low effort because that gives quick replies, and that setting suits conversation, not delegated work. Orca's guide says to set a model only when the user names one; for a flow run, set it every time.

Starting points, to depart from when the work calls for it:

- Most delegated work: the everyday model at medium effort.
- Simple work that is fully specified: a lighter model.
- Hard judgement, such as architecture: the top model. Delegated work rarely needs it.
- Low effort is rarely right for delegated work.
- Inspection: go stronger, and use a different model from the one that wrote the code when one is available.
- Own worktree: when agents would edit the same files at the same time, or the user asks.

A departure the user would want to know about gets a trail marker.

Model names, checked 2026-11-29. They go stale; correct this table when they do.

| | Everyday | Lighter | Top |
|---|---|---|---|
| Claude Code | Opus | Sonnet | Fable |
| Codex | Sol | Terra | Astra |

## What a brief carries

- **The goal**, and where it fits in the run.
- **What done looks like**, in terms the agent can see for itself.
- **The user's decisions that bear on the work, in the user's words.** A decision made in conversation exists nowhere else, and a paraphrase loses its limits.
- **The skills to use, by name.** Always include `autonomy-guide`. No harness can attach a skill to another agent, so a skill the brief does not name is not used. Name the skill and let the agent load it; a summary of a skill drops its steps.
- **What to report:** what was done, the decisions made, and what did not go as briefed.

Point to files by path. Pasted content goes out of date and buries the brief.

Leave out what the repository's own instruction files already say; the agent reads those itself.

## While work is in flight

End your turn only when something is watching the work in flight, or nothing is in flight. Without a watch, a worker finishes or stalls and nobody notices until the user asks.

When you read another session's terminal with `orca terminal read`, do not weigh the `draft` field as what the user intends. It may be the harness's suggested next prompt, or a thought the user chose not to send.

## When a worker asks a question

A worker or subagent asks only when it is blocked or its next step waits for the user. Handle the question in one of three ways:

- **The answer follows from the task or from what the user has said.** Answer it.
- **The answer does not follow, and the step can be backed out of.** In an autonomous run, decide. If the user would want to know, leave a trail marker saying the decision was made on their behalf. In a hands-on run, pass the question to the user.
- **The step waits for the user's permission under `autonomy-guide`.** Pass the question to the user, or hold the step and let the rest of the work go on. Never give that permission yourself.

Pass along the occasional question so the user does not have to change conversations. Do not carry a running conversation between the user and a worker; a user who wants that goes to the worker's session.
