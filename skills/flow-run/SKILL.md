---
name: flow-run
description: Carry one piece of coding work from the request to an open pull request, choosing how much planning it needs and using the stack's other skills at each stage. Use only when the user or a brief asks for a flow run.
---

# flow-run

A **run** is one piece of work carried from the user's request to an open pull request that is ready for the user to merge. It has one branch and one trail. This skill holds the order of the stages; the work of each stage belongs to another skill.

Each stage names its skill. If that skill is not installed, do the stage by your own judgement toward the outcome the stage states.

## Starting

1. **Use the `autonomy-guide` skill.** It says when to decide alone and which steps wait for the user, and the whole run follows it.
2. **Check whether the run is being resumed.** If the branch has a `TRAIL.md`, read it, with any spec and issue files in `.flow-run/`, and carry on from where the work stopped.
3. **Settle the kind of run.** It is autonomous unless the user said hands-on. One exception: in an empty repository the run is hands-on unless the user asked for autonomous, because more is undecided at the start of a project than at any later time. A run started by a brief (the instructions one agent gives another for a job) is autonomous in either case, since no user is in the session.
4. **Choose how much planning the work gets:**
   - **No spec:** one pass, no open decision, nothing risky. Go straight to building.
   - **Short spec:** write a short spec first.
   - **Spec and issues:** the work will not fit one agent's context, so it gets a spec and is split into issues.

   In an autonomous run, when unsure between two, take the heavier.
5. **Tell the user in one line** the kind of run and the planning choice, in those words, so they can override either. Then create the run's branch and go on without waiting for a reply. If the repository does not exist yet, read the next section first.

### When the run creates its repository

Some runs start before the repository exists, from a parent folder or from another repository. Set the new one up before the run's branch.

- **Put it where the user or the starting folder's instructions say.** Otherwise put it beside the other repositories you can see from the starting folder, and say where in your one-line notice. If the starting folder is itself a repository, leave that repository's files and history unchanged.
- **The run lives in the new repository.** Its branch, `TRAIL.md` and `.flow-run/` go there, and every command for the run is run from there. Nothing of the run goes in the folder the session started in.
- **Give the main branch a first commit.** A pull request needs a base to open against. Commit something small to the main branch, such as a README of a few lines, then create the run's branch from it. The work itself goes on the run's branch.
- **Creating the repository on the hosting service waits for the user's permission,** as `autonomy-guide` says. If the user granted it, create it as they named it, and push the main branch before the run's branch. Where they left the name or the visibility open, name it after the project, make it private, and leave a trail marker. If they did not, build and commit locally, and report that the repository and the pull request are waiting for them.

A repository with only that first commit still counts as empty for the rules in this skill.

## Stages

**Planning.** Skip it for "no spec".

- In a hands-on run with decisions still open, offer a grilling session with the `grill-flow` skill.
- Write the spec with the `to-spec` skill.
- For "spec and issues", split it with the `to-issues` skill. Whether the work lands as more than one pull request is decided here, once. The default is one.
- Keep the spec and issues as files in `.flow-run/` on the run's branch unless the user or the repository uses an issue tracker for them. A file needs no setup, and other agents read it by path.

**Building.** Use the `implement` skill.

- When part of the work goes to another agent, read [`references/delegating.md`](references/delegating.md) first.
- In an empty repository there is no existing code for parallel agents to follow. One agent builds a thin slice that runs end to end, alone, and parallel work starts once that slice runs. A small tool with one layer does not need this. Say which case applies.

**Verification.** Use the `verification` skill. The outcome: the change has been shown to work, at one of four levels.

- **Checks only:** tests, types and lint pass. Nothing is run by hand.
- **Ran it:** the agent that wrote the change runs it and records what it saw. This is the default.
- **Independent:** a second agent that did not write the code runs it and gives the verdict.
- **User-run:** the agent writes the steps and the user runs them. This needs a hands-on run.

The user changes the level by naming one. If you cannot reach the level asked for, say which you reached and why, and carry on.

**Inspection.** Use the `inspection` skill. The outcome: a fresh agent that did not write the code has reviewed the diff against the spec, and its findings are fixed or listed as open. An inspection always runs before the pull request first opens. Each round uses a new agent.

Use the `review-loops-guide` skill to decide when to stop going round. Without it: leave the loop when rounds stop making the change better, and list what is still open.

**Landing.** Write the pull request with the `pr` skill.

- The body states the verification level reached. Use the `human-attention-guide` skill for its layout.
- Copy the trail into the body, in one collapsed section below the summary. Remove `TRAIL.md` and the `.flow-run/` folder in the same commit, so they do not reach the main branch. Markers after this point go into the pull request body.

**Shepherding.** Use the `shepherding` skill. The outcome: the pull request's checks pass, review comments are answered, and it is ready for the user. `autonomy-guide` says who merges.

## The trail

The trail is the short list of the run's major moves, kept in `TRAIL.md` at the root of the run's branch. Create the file with the first marker. It is for a person: the user who returns to an autonomous run and may want to change something, and whoever reads the pull request. A trail too long to read in a minute has failed.

- A **marker** records a major decision, surprise, change of plan or workaround. The test is the one in `autonomy-guide`: would the user want to know this on returning, or might they want to change it? What falls below that goes in the commit message.
- A marker is one to three lines: what happened, why, and the alternative if there was a real one.
- When a marker records a decision the user might reverse, commit the work so far first, then add the marker in the commit that acts on the decision. The user can then back the branch up to that point, and the trail rewinds with it.
- Any other marker goes in whichever commit comes next.

A typical run leaves a handful of markers.

## Prototypes

When the user asks for a prototype, the code is meant to be thrown away. Skip tests, inspection and the pull request, which serve code that will be maintained. Run it locally where the user can try it, record one observation that it works, and keep the trail. The user or the repository may say to commit or host a prototype. Turning one into shipped work means starting a new run.

## Ending

Finish with a report to the user, or to the agent that sent the brief: the pull request link first, then the verification level reached, any step left waiting for the user's permission, and what is still open.
