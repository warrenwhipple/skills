# Coding skill stack design

Date: 2026-11-28

Status: draft for Warren's review. No skill has been changed to match it yet.

This document records the design decisions for version one of the coding skill stack, and the reason behind each. The decisions were settled in a question-and-answer session after a survey of twelve published skill stacks. The skills are written from this document, so a skill that disagrees with it is wrong or this document is out of date.

Terms and skill names here are working ones. The vocabulary is an open item, listed at the end.

## Goals

- Warren can hand off a task and walk away, or stay involved, and can change his mind mid-run.
- His attention is the scarce resource. The stack spends agent effort to save it.
- The stack is small enough to audit by reading it.
- Skills give reasons and leave judgment to the agent. They state a hard rule only where reasons alone are known to fail.

## Shape

**The stack is a toolbox plus one thin runner.** Each toolbox skill works alone and takes whatever input it is given: a conversation, a spec, or an issue. The runner holds the order of the stages and the mode. No toolbox skill assumes another ran before it.

Reason: a fixed pipeline fights the user who wants only one stage, such as review alone or implementation without a spec.

**Version one has twelve skills and four guides.**

| Group | Skills |
|---|---|
| Runner | one chaining skill |
| Front end | `grill-flow`, a spec skill, a splitting skill |
| Build | `implement` |
| Back end | a verification skill, a review skill, `pr`, a skill for shepherding an open pull request |
| Support | `research`, `writing-for-agents`, `retro` |

A **guide** is a reference document that several skills point to. It is not invoked directly. The four guides are:

- **Autonomy:** when to keep going, when to ask, and what counts as irreversible.
- **Testing:** how to write tests worth keeping.
- **Review loops:** how to tell a useful loop from a useless one.
- **Writing for human attention:** a short summary on top, with the detail folded away below.

How a guide is packaged so that several installed skills can reach it is an open item.

`tdd` and `implement-spec` are removed. `spec-review` becomes the review skill. `brew-upgrade`, `mirror-check` and `yt-md` stay in the repository and are not part of the stack.

The skill names in the table are the current ones and are not settled. The vocabulary work is not constrained by them, and any skill may be renamed after it.

The stack's skills avoid the names of skills that ship with Claude Code, such as `verify`, `simplify`, `code-review`, `run`, `ship` and `steward`.

## Who may invoke a skill

**Toolbox skills are invocable by agents. The runner and `retro` are user-only.**

Reason: a user-only skill cannot be called by the runner or preloaded into a worker. Claude Code has no setting that means "only when explicitly told". Each toolbox skill's description therefore says to use it only when the user or the runner asks.

## Autonomy

This section is the source for the autonomy guide. It applies to every kind of work: an empty repository, a new feature, or a change to old code.

**A run has two modes: autonomous and hands-on. Autonomous is the default.**

- **Autonomous:** keep working and do not stop to ask. The user is away, or at the keyboard with their attention elsewhere. The run ends at an open pull request that only the user merges.
- **Hands-on:** fast back and forth. The user is present and wants to steer, so the agent asks at decisions and shows work early.

The user switches mode at any time by saying so, including by sending a message while an autonomous run is in progress.

**The line for stopping is irreversibility, not difficulty.** An autonomous agent makes any decision it can back out of, including weighty ones such as a storage choice or an authentication library. Code is cheap to rewrite, so writing the wrong code is not an irreversible act.

An action is irreversible, or close enough to treat as such, when it does one of these:

- deletes or overwrites data that cannot be restored
- spends money
- publishes, or sends a message to people
- gives other people work they did not ask for, such as committing to a branch that others build on

An autonomous agent does not take such an action without permission. It stops, or it finishes everything else and leaves that step for the user.

**Weighty reversible decisions get a checkpoint.** A checkpoint is a commit plus a trail entry, made at the decision. It makes the decision easy to find and easy to back out of.

There is no third mode in which the agent decides whether a question is worth interrupting the user. Reason: the agent would spend effort deciding whether to notify, and the trail serves the same need.

Running several agents down different branches of a hard decision is out of scope for version one.

**The mode is set by the user's word, not inferred.** An agent often cannot tell where the user is. The user may walk away without saying so, or may be nearby and busy with other work. A worker started by an orchestrator may never see the user at all. So a run is autonomous unless the user has said it is hands-on.

The mode does not follow the harness's effort setting. Effort is documented as how much the model spends, and it only partly affects how often the model checks in. A skill can read it in Claude Code and not in Codex. A mode may set the effort where the harness allows it, not the other way round.

The rule about irreversible actions holds in both modes.

### Orchestrators and workers

This part is provisional. Warren does not yet have a settled view of how questions should move between a user, an orchestrator and its workers. Retros review it.

**The mode belongs to the run. Workers are always autonomous.** A worker makes the decisions it can back out of and records them. It asks only when it is blocked or the next step is irreversible. Reason: a worker that asks at every decision turns the run into chatter between agents.

**When a worker does ask, the orchestrator handles it in one of three ways:**

- **The answer follows from the task or from what the user has said.** The orchestrator answers.
- **The answer does not follow, and the step can be backed out of.** In an autonomous run the orchestrator decides and records the decision in the trail as one made on the user's behalf. In a hands-on run it passes the question to the user.
- **The step is irreversible.** The orchestrator never gives that permission itself. It passes the question to the user, or holds the step until the user returns and lets the rest of the work go on.

**Hands-on work happens in the session the user is in.** That is usually the orchestrator's own session. An orchestrator passes along the occasional question so that the user does not have to switch conversations. It does not carry a running conversation between the user and a worker. A user who wants that goes to the worker's session.

## The trail

**An autonomous run keeps one append-only log file on its branch.** The name of this file is an open item. It is not called a decision log, because that term commonly means a lasting record similar to architecture decision records.

An entry records one of: a close-call decision, a surprise, a change of plan, or a workaround. Each entry says what happened or was chosen and over what alternative, why, the cost if it was wrong, and the commit. The entry is added in the same commit that acts on it, so backing the branch up to a commit also rewinds the log.

At the end of the run the entries are copied into the pull request body, folded away below the summary, and the file is removed so that it does not reach the main branch. Some repositories squash commits on merge. The copy in the pull request is then the record that survives.

Reason: the user can return to an autonomous run, read the trail, and back the run up to the point where it went wrong. A run that keeps going and can be rewound is usually worth more than a run that waits.

## Front end

**The runner chooses how much front end a task gets, states the choice in one line, and the user can override it.**

- **Small:** one pass, no open decision, nothing risky. The task goes straight to implementation.
- **Medium:** the task gets a short spec.
- **Large:** work that will not fit one agent's context gets a spec and is split into issues.

Grilling is offered only when decisions are open, and only in hands-on mode. An autonomous run that is unsure of the size takes the heavier one.

**Specs and issues default to files on the run's branch, removed before merge.** No issue tracker is assumed. Reason: a file needs no setup, workers read it by path, and throwaway repositories should not fill a tracker.

## Testing

**A testing guide replaces the `tdd` skill.** Writing the test first is allowed and not required. Where the guide lives, and how `implement` points to it, is decided when those are written.

The guide is written after a fresh look at the testing research. The published evidence does not show that test-first helps agents, and it may change, so the detail stays in the research notes and the guide carries only light reasons.

Any term of art the guide uses, such as "seam", is defined in the glossary or left out.

## Verification

**Verification has four levels. "Ran it" is the default.**

- **Checks only:** tests, types and lint pass. Nothing is run.
- **Ran it:** the agent that wrote the change runs it and records what it saw.
- **Independent:** a second agent that did not write the code runs it and gives the verdict.
- **User-run:** the agent writes the steps and the user runs them.

The kind of work sets the form of the proof, not the level: a screenshot for a web page, command output for a command-line tool, a request and response for an API. A change with nothing to run can reach "checks only" at most.

The user raises or lowers the level by naming it. "Checks only" suits fast hands-on loops, such as tuning a user interface while watching. "User-run" needs hands-on mode.

The pull request states the level reached. If the agent could not reach the level asked for, it says which it reached and why, and an autonomous run still opens the pull request.

Reason for the default: an agent that knows it must verify its own change in the same session tends to build the change in a more verifiable way.

## Review loops

This section is the source for the review loops guide. The review skill and the shepherding skill both point to it.

A change can meet three kinds of review:

- **The stack's own review**, before the pull request opens.
- **Continuous integration**, which runs checks on the pull request and reports pass or fail.
- **Review bots**, which leave comments through the platform's review system.

A repository may have none, some or all of the last two, and one bot can act as both. The agent finds out what exists and never waits on something that may not be there.

**The purpose of review is a better change. The danger is a loop that stops making the change better.** Two failures are known:

- **Drift:** fixes pull the work away from the request, toward building something nobody asked for.
- **Repetition:** rounds repeat work. One round reverses the last, reviewers and authors argue without progress, or the findings shrink to nits.

A loop that is not getting closer is worse than stopping. The agent leaves a loop when it sees drift or repetition, whether that is after the second round or the fifth. It says in the pull request that it stopped, and it lists what is still open. Stopping is not approval.

After about three rounds the agent writes one line in the trail saying why another round is worth it. This is a prompt to look for the two failures, not a cap. Reason: other stacks report that loops grow when nothing asks the agent to check.

## The stack's own review

**The stack's own review always runs before the first pull request.** Each round uses a fresh reviewer that is given the diff and the spec.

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

The default notation for a collapsed section, and the guide's name, are open items. Each platform folds text in its own way, and one repository Warren works in has its own convention.

## Prototypes

**A prototype explores an idea. Its code is meant to be thrown away.**

The defaults follow from that. Tests, review and a pull request serve code that will be maintained, so a prototype skips them. It runs locally, where the user can try it. It keeps one observation that the thing works, and the trail.

Contexts differ. Some repositories keep prototypes in a set place, and some prototypes are worth committing or hosting where others can reach them. The user or the repository says so.

Turning a prototype into shipped work means starting a normal run on it.

## Empty repositories

An empty repository follows the autonomy guide like any other work. Two points are particular to it.

- **Nothing exists to copy.** The first code written becomes the pattern later work follows, and parallel workers have nothing shared to follow. One agent therefore builds a thin end-to-end slice alone, and parallel work starts after that slice runs. A one-layer script or small tool does not need this, and the agent says which case applies.
- **The default mode is hands-on**, unless the user asks for autonomous. More is undecided at the start of a project than at any later time, so it is when a present user adds most.

This is the least proven part of the design. No source compares starting with an end-to-end slice against starting without one.

## Orca and orchestration

**The stack works alongside Orca's `orchestration` and `orca-cli` skills and does not replace or edit them.**

Orca's guide governs how to use its commands. The stack governs worker briefs, review, the trail and landing, and its requirements travel in the brief that a worker is given. Reason: edited copies of Orca's skills would drift from its command-line tool on each release, and the Orca app does not need the skills changed.

**By default the orchestrating agent hands work to other agents itself.** The user writes a handoff by hand only when the work must cross into a system the orchestrator cannot reach.

Orchestration needs more design. The stack and Orca both use the words "review", "hand off" and "fan out", and both have views on workers and worktrees. The vocabulary work settles which words the stack uses and how they sit beside Orca's. A retro after the first real run checks for collisions.

## Repository overrides

**Every default above can be overridden by a repository's `AGENTS.md`.** The runner looks for repository rules at three points: at each checkpoint, before the pull request opens, and at the end of the run. Updating an issue tracker at each checkpoint is an example.

## Open items

- **Vocabulary.** A first glossary comes next and is adjusted as each skill is written. Terms should avoid very common meanings elsewhere. The names of the two modes, of a run, of a checkpoint and of the trail are not final.
- **Orchestration.** How the stack's terms and worker handling sit beside Orca's, and whether the provisional rules for worker questions hold up in real runs.
- **Guides.** How a guide is packaged for several installed skills, and the notation for collapsed sections.
- **The testing guide.** Written after a fresh look at the research.
- **`writing-for-agents`.** It is revised first, because every other skill is written to it.
- **Install.** Skills install at the user level for now. The install guide should check that Orca's skills are present for each harness.
