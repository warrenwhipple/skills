# Flow stack design

Date: 2026-11-29

Status: version one of the skills is written to match this document. No real run has tested it yet.

This document records the design decisions for version one of the flow stack, the coding skill stack in this repository, and the reason behind each. The decisions were settled in a question-and-answer session after a survey of twelve published skill stacks. The skills are written from this document, so a skill that disagrees with it is wrong or this document is out of date.

Terms follow [`GLOSSARY.md`](../GLOSSARY.md). Skill names here are working ones.

## Goals

- The user can hand off a task and walk away, or stay involved, and can change their mind mid-run.
- The user's attention is the scarce resource. The stack spends agent effort to save it.
- The stack is small enough to audit by reading it.
- Skills give reasons and leave judgment to the agent. They state a hard rule only where reasons alone are known to fail.

## Shape

**The stack is a set of independent skills plus one thin run skill, `flow-run`.** Each independent skill works alone and takes whatever input it is given: a conversation, a spec, or an issue. The run skill holds the order of the stages and knows whether the run is autonomous or hands-on. No other skill assumes another ran before it.

Reason: a fixed pipeline fights the user who wants only one stage, such as inspection alone or implementation without a spec.

**Version one has twelve skills and four guides.**

| Stage | Skills |
|---|---|
| The whole run | `flow-run`, which chains the others |
| Planning | `grill-flow`, `to-spec`, `to-issues` |
| Building | `implement` |
| Checking | `verification`, `inspection` |
| Landing | `pr`, `shepherding` |
| Support | `research`, `writing-for-agents`, `retro` |

A **guide** is a small skill that holds reference material several skills need. Other skills call it by name, and its skill name ends in `-guide`, as in `autonomy-guide`. The four guides are:

- **Autonomy:** when to keep going, when to ask, and what counts as irreversible.
- **Testing:** how to write tests worth keeping.
- **Review loops:** how to tell a useful loop from a useless one.
- **Writing for human attention:** a short summary on top, with the detail folded away below.

Each guide is packaged as a skill because a skill can count only on its own folder and on other installed skills: someone may install the stack at the user level, on a machine without this repository. Reference material that one skill alone needs stays in that skill's `references/` folder. This is a first choice, to be looked at again if the guides are not being called when they should be.

`implement-spec` is removed, and `flow-run` does its job. `spec-review` has become `inspection`, and `tdd` has become `testing-guide`. The four guides are `autonomy-guide`, `testing-guide`, `review-loops-guide` and `human-attention-guide`. `brew-upgrade`, `mirror-check` and `yt-md` stay in the repository and are not part of the stack.

The skill names in the table are the current ones and are not settled. The vocabulary work is not constrained by them, and any skill may be renamed after it.

The stack's skills avoid the names of skills that ship with Claude Code, such as `verify`, `simplify`, `code-review`, `run`, `ship` and `steward`.

## Who may invoke a skill

**Every skill in the stack is invocable by agents except `retro`, which is user-only.** That includes the run skill, because a run may be started by a brief from a higher-level agent.

Reason: a user-only skill cannot be called by the run skill or loaded by a worker. Claude Code has no setting that means "only when explicitly told". Each skill's description therefore says to use it only when the user, a brief or the run skill asks.

## Autonomy

This section is the source for the autonomy guide, the `autonomy-guide` skill. It applies to every kind of work: an empty repository, a new feature, or a change to old code.

**A run is either autonomous or hands-on. Autonomous is the default.**

The stack does not call these modes, because the harnesses use that word for features of their own.

- **Autonomous:** keep working and do not stop to ask. The user is away, or at the keyboard with their attention elsewhere. The user may still drop in a comment to steer, and the run stays autonomous. The run ends at an open pull request that only the user merges.
- **Hands-on:** fast back and forth. The user is present and wants to steer, so the agent asks at decisions and shows work early.

The user switches a run from one to the other at any time by saying so, including by sending a message while an autonomous run is in progress.

**The line for stopping is irreversibility, not difficulty.** An autonomous agent makes any decision it can back out of, including weighty ones such as a storage choice or an authentication library. Code is cheap to rewrite, so writing the wrong code is not an irreversible act.

An action is irreversible, or close enough to treat as such, when it cannot be put back the way it was. It does one of these:

- deletes or overwrites data that cannot be restored
- spends money
- publishes, or sends a message to people
- gives other people work they did not ask for, such as committing to a branch that others build on

An autonomous agent does not take such an action without permission. It stops, or it finishes everything else and leaves that step for the user.

**Weighty reversible decisions get a trail marker.** A marker is a few lines in the trail. The agent commits the work so far before acting on such a decision, so the decision is easy to find and easy to back out of.

There is no third kind of run in which the agent decides whether a question is worth interrupting the user. Reason: the agent would spend effort deciding whether to notify, and the trail serves the same need.

Running several agents down different branches of a hard decision is out of scope for version one.

**Whether a run is hands-on is set by the user's word, not inferred.** An agent often cannot tell where the user is. The user may walk away without saying so, or may be nearby and busy with other work. A worker started by an orchestrator may never see the user at all. So a run is autonomous unless the user has said it is hands-on.

The choice does not follow the harness's effort setting. Effort is documented as how much the model spends, and it only partly affects how often the model checks in. A skill can read it in Claude Code and not in Codex. A run may set the effort where the harness allows it, not the other way round.

The rule about irreversible actions holds in both kinds of run.

### Orchestrators and workers

This part is provisional. The author does not yet have a settled view of how questions should move between a user, an orchestrator and its workers. Retros review it.

**Autonomous or hands-on belongs to the run. Workers are always autonomous.** A worker makes the decisions it can back out of and records them. It asks only when it is blocked or the next step is irreversible. Reason: a worker that asks at every decision turns the run into chatter between agents.

**When a worker does ask, the orchestrator handles it in one of three ways:**

- **The answer follows from the task or from what the user has said.** The orchestrator answers.
- **The answer does not follow, and the step can be backed out of.** In an autonomous run the orchestrator decides. If the decision is weighty, it leaves a trail marker that says the decision was made on the user's behalf. In a hands-on run it passes the question to the user.
- **The step is irreversible.** The orchestrator never gives that permission itself. It passes the question to the user, or holds the step until the user returns and lets the rest of the work go on.

**Hands-on work happens in the session the user is in.** That is usually the orchestrator's own session. An orchestrator passes along the occasional question so that the user does not have to switch conversations. It does not carry a running conversation between the user and a worker. A user who wants that goes to the worker's session.

## The trail

**A run keeps a trail on its branch: a short list of its major moves.** The file is `TRAIL.md`. Each item is a trail marker. The trail is not called a decision log, because that term commonly means a lasting record similar to architecture decision records.

**The trail is for a person, so it is short.** It serves two readers: the user who returns to an autonomous run and may want to change something, and the person who reads the pull request. A typical run leaves a handful of markers. A trail too long to read in a minute has failed at its job.

A marker records a major decision, surprise, change of plan or workaround. The test is whether the user would want to know it on returning, or might want to change it. Anything below that bar stays in the commit message and the session transcript, which remain available for a retro.

A marker is one to three lines: what happened and why, and the alternative when there was a real one.

A marker does not need a commit of its own. When it records a decision the user might reverse, the agent first commits the work so far, then adds the marker in the commit that acts on the decision. That gives a clean point to return to, and git shows which commit it was. Backing the branch up to that point also rewinds the trail. Any other marker goes into whatever commit comes next.

At the end of the run the trail is copied into the pull request body, folded away below the summary, and the file is removed so that it does not reach the main branch. Some repositories squash commits on merge. The copy in the pull request is then the record that survives.

Reason: the user can return to an autonomous run, read the trail, and back the run up to the point where it went wrong. A run that keeps going and can be rewound is usually worth more than a run that waits.

## Planning

**The run skill chooses how much planning the work gets, states the choice in one line, and the user can override it.**

- **No spec:** one pass, no open decision, nothing risky. The work goes straight to implementation.
- **Short spec:** the work gets a short spec first.
- **Spec and issues:** work that will not fit one agent's context gets a spec and is split into issues.

The run skill states the choice in those words. The stack does not call these sizes, because Claude Code uses small, medium and large for a setting of its own.

Grilling is offered only when decisions are open, and only in a hands-on run. An autonomous run that is unsure which to choose takes the heavier one.

**Specs and issues default to files in `.flow-run/` on the run's branch, removed when the pull request opens.** No issue tracker is assumed. Reason: a file needs no setup, workers read it by path, and throwaway repositories should not fill a tracker.

## Testing

**A testing guide replaces the `tdd` skill.** Writing the test first is allowed and not required. The guide is a small skill, and `implement` calls it by name.

The guide is written after a fresh look at the testing research. The published evidence does not show that test-first helps agents, and it may change, so the detail stays in the research notes and the guide carries only light reasons.

Any term of art the guide uses, such as "seam", is defined in the glossary or left out.

## Verification

**Verification has four levels. "Ran it" is the default.**

- **Checks only:** the automated checks pass: tests, types and lint. Nothing is run by hand.
- **Ran it:** the agent that wrote the change runs it and records what it saw.
- **Independent:** a second agent that did not write the code runs it and gives the verdict.
- **User-run:** the agent writes the steps and the user runs them.

The kind of work sets the form of the evidence, not the level: a screenshot for a web page, command output for a command-line tool, a request and response for an API. A change with nothing to run can reach "checks only" at most.

The user raises or lowers the level by naming it. "Checks only" suits fast hands-on loops, such as tuning a user interface while watching. "User-run" needs a hands-on run.

The pull request states the level reached. If the agent could not reach the level asked for, it says which it reached and why, and an autonomous run still opens the pull request.

Reason for the default: an agent that knows it must verify its own change in the same session tends to build the change in a more verifiable way.

## Review loops

This section is the source for the review loops guide. The inspection skill and the shepherding skill both point to it.

A change can be looped on by three things:

- **The inspection**, the stack's own review before the pull request opens.
- **Checks** in continuous integration, which run on the pull request and report pass or fail.
- **Review** by bots or people, who leave comments through the platform's review system.

A repository may have none, some or all of the last two, and one bot can act as both. The agent finds out what exists and never waits on something that may not be there.

**The purpose of all three is a better change. The danger is a loop that stops making the change better.** Two failures are known:

- **Drift:** fixes pull the work away from the request, toward building something nobody asked for.
- **Repetition:** rounds repeat work. One round reverses the last, reviewers and authors argue without progress, or the findings shrink to nits.

A loop that is not getting closer is worse than stopping. The agent leaves a loop when it sees drift or repetition, whether that is after the second round or the fifth. It says in the pull request that it stopped, and it lists what is still open. Stopping is not approval.

After about three rounds the agent leaves a one-line trail marker saying why another round is worth it. This is a prompt to look for the two failures, not a cap. Reason: other stacks report that loops grow when nothing asks the agent to check.

## Inspection

**An inspection always runs before the first pull request.** Each round uses a fresh agent that is given the diff and the spec.

When a loop ends with findings still open on code that touches authentication, payments or data loss, the pull request carries a prominent warning.

## After the pull request opens

The shepherding skill gives reasons, with no step list.

- The user's attention is the scarce thing, so the goal is a pull request that is ready for them.
- Getting continuous integration to pass is a real goal. Fixing a small complaint is fine when it gets the checks green.
- A bot's comment is a claim. It is worth acting on once it has been checked against the code.
- The review loops guide applies here as it does before the pull request.

## Landing

**By default a run lands as one pull request**, however many workers and commits it took.

Whether to split the work across several pull requests is one question asked while planning large work. It is decided then, and later agents do not revisit it. The main reason to split is other work in progress that needs to see this work early, to avoid merge trouble.

Showing progress to colleagues is a matter for each repository, not for the stack.

## Writing for human attention

This section is the source for the guide of the same name. Skills that write pull requests, issues and other text a person reads point to it.

Agents benefit from a great deal of detail. A person facing the same detail sees a wall of text. Text for both readers therefore has two parts:

- **On top:** a short summary of what matters most, written for the person.
- **Below:** the detail in collapsed sections, which a person opens when they want it and an agent reads in full.

Collapsed sections are not nested. The trail in a pull request is one such section.

The guide is `human-attention-guide`. Each platform folds text in its own way, so the guide names the notation for each and puts a repository's own convention first.

## Prototypes

**A prototype explores an idea. Its code is meant to be thrown away.**

The defaults follow from that. Tests, inspection and a pull request serve code that will be maintained, so a prototype skips them. It runs locally, where the user can try it. It keeps one observation that the thing works, and the trail.

Contexts differ. Some repositories keep prototypes in a set place, and some prototypes are worth committing or hosting where others can reach them. The user or the repository says so.

Turning a prototype into shipped work means starting a normal run on it.

## Empty repositories

An empty repository follows the autonomy guide like any other work. Two points are particular to it.

- **Nothing exists to copy.** The first code written becomes the pattern later work follows, and parallel workers have nothing shared to follow. One agent therefore builds a thin end-to-end slice alone, and parallel work starts after that slice runs. A one-layer script or small tool does not need this, and the agent says which case applies.
- **The run is hands-on by default**, unless the user asks for autonomous. More is undecided at the start of a project than at any later time, so it is when a present user adds most.

This is the least proven part of the design. No source compares starting with an end-to-end slice against starting without one.

## Orca and orchestration

**The stack works alongside Orca's `orchestration` and `orca-cli` skills and does not replace or edit them.**

Orca's guide governs how to use its commands. The stack governs briefs, inspection, the trail and landing, and its requirements travel in the brief that a worker is given. Reason: edited copies of Orca's skills would drift from its command-line tool on each release, and the Orca app does not need the skills changed.

**By default the orchestrator hands work to other agents itself.** The user writes a handoff by hand only when the work must cross into a system the orchestrator cannot reach.

**The orchestrator chooses how each piece of delegated work is run, and chooses on purpose.** For each brief it decides three things: which model, which effort level, and whether the work gets its own worktree. Reason: these choices set the cost, the speed and the quality of the result, and a default applied without thought is usually wrong for either the easy work or the hard work.

**Delegated work does not inherit the orchestrator's model and effort.** The user often talks to a top model at low effort, because that gives quick replies in conversation. That setting suits the conversation and not the delegated work. This overrides Orca's guide, which says to add a model only when the user names one.

These are the starting points, held loosely:

- **Most delegated work** goes to the everyday model at medium effort.
- **Simple, fully specified work** can go to a lighter model.
- **The top model** is for hard judgement: architecture, deep theory, and perhaps hard orchestration. Delegated work rarely needs it.
- **Low effort** is rarely right for delegated work.
- **Inspection** is a reason to go stronger. An inspector on a different model from the writer is worth having when one is available.
- **A worker gets its own worktree** when agents would edit the same files at once, or when the user asks. This follows Orca's guide.

A departure from these that the user would want to know about gets a trail marker. Skills do not name models, because names go stale and differ between harnesses. One place maps "everyday", "lighter" and "top" to real model names for each harness. In Claude Code today those are Opus, Sonnet and Fable.

**A hands-on run still delegates.** The orchestrator stays quick to answer the user while workers and subagents do long work in the background. A grilling session with background research is an example.

This is a first sketch. A later project should explore model and effort choices for delegated work more fully, including which model orchestrates best.

Orchestration needs more design. The glossary sets which words the stack uses beside Orca's. A retro after the first real run checks for collisions.

## Repository overrides

**Every default above can be overridden by a repository's `AGENTS.md`.** The run skill looks for repository rules at three points: at each trail marker, before the pull request opens, and at the end of the run. Updating an issue tracker at each marker is an example.

## Open items

- **Vocabulary.** The first pass is in `GLOSSARY.md`. It is adjusted as each skill is written.
- **Orchestration.** How the stack's terms and worker handling sit beside Orca's, and whether the provisional rules for worker questions hold up in real runs. A later project explores model and effort choices for delegated work, and which model orchestrates best.
- **Guides.** Whether guides packaged as small skills are called reliably in real runs.
- **A first real run.** Every skill was read cold by a fresh agent, and none has been used on real work.
- **Install.** Skills install at the user level for now. The install guide should check that Orca's skills are present for each harness.
