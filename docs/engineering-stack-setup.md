# Setting up a project for the engineering stack

A one-time guide for preparing a project repo to use this repo's engineering skills: `to-spec`, `to-issues`, `flow-run` and the skills it calls, usually after a `grill-flow` session.

The skills assume no issue tracker, labels, or file layout. They use what is clear from context or the user's instructions, and ask otherwise. Setup writes those answers into the project once, so the skills find them in context and stop asking.

Hand this guide to an agent in the target project, or follow it by hand. Explore, present what you found, confirm with the user, then write.

## 1. Explore

Read whatever exists in the target project; don't assume:

- `git remote -v`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the root: does either exist, and is one a link to the other? Is there already an `## Agent skills` section?
- An existing glossary or `docs/adr/`. The skills use them when present; setup does not create them.
- The project's and the user-level skills folders: which skills are installed, and are any copies stale?
- Any existing folder of local specs or issue files: a sign a local-files convention is already in use.

## 2. Install the skills

Follow [installing-skills.md](installing-skills.md), per repo or at the user level.

The engineering skills are the flow stack listed in this repo's `AGENTS.md`. Install them together: `flow-run` and the other skills call each other by name. If a run will hand work to separate worker agents, install the skills where those workers can see them.

## 3. Choose the issue tracker

Pick where this project actually tracks work. Lead with the recommendation so the user can accept it in a word.

- **Linear**: the default for real projects, especially work spanning several repos. Record the Linear team, and the project if there is one.
- **GitHub Issues**: for a project tracked in its own GitHub repo. A GitHub tracker needs a reachable repo: `gh repo view` must print the project from inside the folder before going further.
- **Local files**: for throwaway or experimental repos whose issues would only be noise in Linear, such as a repo for trying out a skill set. Issues live as Markdown files in the repo. See [Local files](#local-files) below.
- **Other**: ask the user to describe the workflow in a paragraph and record it as prose.

## 4. Choose labels

The skills apply labels only when the project's instructions call for them, and never apply a "ready for an agent" label by default.

Ask whether the project wants any labels applied to new specs or issues. If it does, record the exact label strings the tracker already uses, so the skills reuse them instead of creating near-duplicates. If the project wants a triage vocabulary and has none, Pocock's five roles are a reasonable start: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`.

## 5. Write it into the project

Pick the file to edit:

- If `CLAUDE.md` is a link to `AGENTS.md`, edit `AGENTS.md`.
- Else if `CLAUDE.md` exists, edit it; else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which to create.

If an `## Agent skills` section already exists, update it in place rather than adding a second one. Don't touch the surrounding sections. Show the user a draft before writing.

```markdown
## Agent skills

### Issue tracker

[Linear team X, project Y | GitHub Issues in owner/repo | local files under <folder>]. [For GitHub: see docs/agents/issue-tracker.md for commands.]

### Labels

[None applied by default | the label strings to apply, and when].

### Specs

[Where specs live: in the tracker as an issue, or as files under <folder>].

### How far agents go

[Who merges, what a merge deploys to, and any step here that waits for the user].
```

Keep it short: this section loads into every agent session in the project. For GitHub, also copy the [GitHub](#github-issues) reference below into `docs/agents/issue-tracker.md`, since agents get its blocking and sub-issue commands wrong without it. When labels are chosen on GitHub, create any the repo lacks with `gh label create`.

## 6. Let sessions read the folders that briefs point to

A run is often started by a brief that points to a file outside the folder its session runs in, such as a design note in the user's notes repository. The harness then stops and asks for permission to read it. In an autonomous run nobody is there to answer, and the run waits at the prompt until the user happens to look.

Ask the user which folders their briefs point to, and give sessions read access to them ahead of time. Do this for each folder where runs are commonly started, including a parent folder that holds several repositories.

Grant read access only. A run that needs to write there will ask, and the user can widen the access if that proves a nuisance.

In Claude Code this is an allow rule in the starting folder's `.claude/settings.json`, or in `~/.claude/settings.json` to cover every session on the machine. Here `~/notes` stands for the folder to be read:

```json
{
  "permissions": {
    "allow": ["Read(~/notes/**)"]
  }
}
```

For another harness, check its documentation for the matching setting.

## Tracker reference

### Linear

- Use whichever Linear tool the session has: Linear's MCP connector, or Orca's Linear commands. Check the tool's parameters rather than guessing field names.
- Linear has native parent issues (sub-issues) and blocking relations. Use them for a spec's issues and for "blocked by" edges, rather than writing them as text.
- Labels belong to teams in Linear and differ between them. List the team's labels before applying one.
- Search for an existing matching issue before creating one.

### GitHub Issues

Use the `gh` CLI. These commands come from Pocock's GitHub tracker template.

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments` with `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`. Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub has native issue dependencies. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the numeric database id from `gh api repos/<owner>/<repo>/issues/<n> --jq .id`, not the `#number`. Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. An issue is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (0 means it can start).
- **Comment**: `gh issue comment <number> --body "..."`.
- **Labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`.
- **Close**: comment first with `gh issue comment`, then `gh issue close <number>`. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

`gh` infers the repo from `git remote -v`. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` in a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

### Local files

For repos that should stay out of the real tracker.

- One folder per feature, holding `spec.md` and one file per issue, `<NN>-<slug>.md`, numbered from `01` in dependency order. Never a single combined issues file.
- Each issue file has a `Blocked by:` line near the top. An issue is unblocked when every issue it lists is done.
- Record state as a `Status:` line near the top, and append discussion under a `## Comments` heading at the bottom.
- Choose the parent folder with the user and record it in the `## Agent skills` section. Pocock uses `.scratch/<feature>/`.
