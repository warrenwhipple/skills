# Writing a skill

What applies when the document is a skill, on top of this skill's `SKILL.md`.

## The description

The harness shows the agent every installed skill's name and description, and the agent picks a skill from that list. The body loads only once the skill is picked, so the description decides whether the skill is used.

- Put the main use first. When many skills are installed, harnesses shorten descriptions or drop them, and the opening words are what survives.
- Say what the skill is for and when to use it, in plain words, briefly.
- Leave the steps out. An agent that reads a summary of the steps in the description may follow the summary and skip the body.
- Choose a name that makes sense alone, since the name may be all that is shown.
- Add a trigger phrase, or a "not for" clause, after you have seen the skill missed or picked wrongly in real work. Until then, plain and short is safest across harnesses.

## Who can invoke it

Leave a skill open for agents to invoke by default. When one agent directs others, it tells them which skills to use, and a skill closed to agents cannot be reached that way.

The test: would an agent that is directing other agents ever tell one of them to use this skill? If so, keep it open. Make a skill user-only when it should run only because a person at the keyboard asked for it.

User-only needs a setting for each harness:

- **Claude Code**: add `disable-model-invocation: true` to the frontmatter. The user runs it with `/name`.
- **Codex**: add a file `agents/openai.yaml` in the skill folder containing:

  ```yaml
  policy:
    allow_implicit_invocation: false
  ```

  The user runs it with `$name` or picks it through `/skills`.

Set both, then run the skill by name in each harness to confirm it works. Keep a short description on a user-only skill; it is what the user sees in the picker.

## Frontmatter

`name` matches the folder name. Beyond `name` and `description`, use only fields from the Agent Skills specification, plus `disable-model-invocation` where a skill is user-only. Claude Code and Codex ignore fields they do not know, but stricter validators and the upload to claude.ai reject them, so each extra field is a cost if the skill is ever packaged.

## Reference files

Put material that only some uses need in a file under `references/`, and name that file in `SKILL.md` with the situation in which to read it: "When the document is a skill, also read…". A file that is named without a situation is rarely opened.

Link reference files from `SKILL.md` directly. A reference that is reached only through another reference tends to go unread.

Keep in `SKILL.md` itself whatever every use needs.

## Material several skills share

A skill can count on its own folder and on other installed skills, and on nothing else: it may be installed alone, on a machine without the repo it came from. So material that one skill needs goes in that skill's `references/`. Material that several skills need becomes a small skill of its own, holding reference and no steps, and the others call it by name.

## Calling another skill

When a skill needs another skill, name it in the step that uses it: "Use the `testing-guide` skill for this step." A general mention at the top is forgotten by the time the step arrives.

## Checks after a change

- Run a frontmatter validator if one is installed. The skill-authoring skills that ship with Claude Code and Codex each include one.
- Start a new session in each harness you use and confirm the skill is listed.
- Have a fresh agent read the skill cold, as `SKILL.md` describes under Upkeep.

## Harness limits

Facts, checked on 2026-11-29 against Claude Code 2.1.332 and Codex 0.172.0. They change between versions. They are limits to stay inside; none is a length to aim for.

- **Description length**: the specification and Codex allow 1,024 characters. Claude Code shows up to 1,536.
- **The skill list**: Claude Code gives the list about 1% of the context window and drops the descriptions of the least-used skills when it overflows, keeping names. Codex gives it about 2%, shortens every description, then falls back to names only.
- **After compaction** (when a long session's earlier context is replaced by a summary): Claude Code keeps the first 5,000 tokens of a loaded skill. Put what must survive a long session early in the body.
- **Plugin skills in Codex**: a skill delivered by a plugin or a remote provider is cut at 8,000 bytes, and the model is not told. A skill installed as a local folder is loaded whole.
