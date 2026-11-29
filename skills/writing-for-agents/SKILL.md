---
name: writing-for-agents
description: How to write lasting instructions for agents, meaning skills, AGENTS.md and CLAUDE.md, and guides. Use when creating or editing one of those. Not for issues, pull requests, reports or briefs.
---

# writing-for-agents

This covers instructions that stay around and that agents follow on later work: a skill, an `AGENTS.md` or `CLAUDE.md`, a guide that skills point to. Issues, pull requests, reports and briefs are outside it. (A brief is the instructions one agent gives another for a single job.) People read those too, and they serve one piece of work.

- When the document is a skill, also read [`references/skills.md`](references/skills.md).
- When it is an `AGENTS.md` or `CLAUDE.md`, also read [`references/agents-md.md`](references/agents-md.md).

## The test for every line

Ask of each line: **would the agent get this wrong without it?**

Current agents are capable and read every line as something to act on. A line they did not need still pulls on their behaviour, so extra instruction makes the work worse, and it hides the lines that matter.

Lines that pass the test:

- Something the agent cannot find by looking: a convention nobody wrote down, the reason behind a choice, a trap the code does not show.
- The context for a judgement call: what the work is for, who uses the result, what matters most when two aims pull apart.
- A place where the agent's default is wrong for this work.

Lines that fail it:

- What the agent does anyway, such as being careful or thorough.
- What it can read from the repo: scripts, config, folder layout, a command's help text. A copy in the document goes out of date, and the original does not.
- History: how the document came to say this, or what it used to say.
- Coaching on how to think.

The test is about fit. A long document where every line passes is fine, and a short one that leaves out needed context is not.

## Rules and guidance

Decide what each instruction is, because agents follow wording to the letter.

A **rule** always holds. State it plainly, say what it covers, and give a short reason. The scope keeps the rule from being applied where you did not mean it. The reason lets the agent settle a conflict between two rules, and a case the rule did not foresee.

> Commit generated files in their own commit, so a reviewer can skip them.

If breaking a rule would be costly, back it with a check: a hook, a test, a validator, a permission setting. A sentence asks; a check holds every time.

**Guidance** is a default the agent may depart from. Give the default, the reason, and when to depart.

> Use the existing date helper for date arithmetic, so time zones are handled in one place. Write new date code only where the helper cannot express what you need.

Write guidance as guidance. Guidance worded as a rule will be followed where it should have bent. A hedge such as "try to" or "if possible" has the opposite fault: it says the instruction can bend and does not say when, and agents take it as leave to do less.

Say what to do. "Write comments of one line" works better than a ban on long comments, because it names the target. When you do need a ban, give its scope and reason like any rule.

Use plain sentences without capitals for emphasis. A plainly stated rule is followed, and emphasis leads the agent to apply the rule more widely than you meant.

## Wording that gets read too literally

Limits, hedges and filters are followed exactly as written, which is often not what the writer meant. These four pairs show the pattern. They illustrate it; they are not a list to match against.

| Written | What the agent did | Write this |
|---|---|---|
| "Narrate at most one short line." | Wrote nothing at all through a long piece of work. | "Say what you are doing when you start a new stage, in a line, so the user can follow." |
| "Optionally, run the second reviewer." | Never ran it. | "Run the second reviewer when the change touches payments or sign-in." |
| "Only report high-severity issues." | Found fewer issues of every kind. | "Report every issue you find, each with a severity. Filtering happens afterwards." |
| "Ask before sending anything to people outside this conversation." | Stopped to ask about routine steps. | "Ask before emailing or posting to anyone. Running local tests and reading files need no approval; they change nothing outside this machine." |

The fix is the same each time: where you were about to write a limit or a hedge, write when the behaviour is wanted and why.

Check each instruction's scope too. An instruction given about one case is applied to that case, and the agent will not extend it to similar ones. If it should cover them, say so.

## Steps

Make a step required only when skipping it causes a problem you can name, and name it. Every required step is done on every piece of work, however small, so a long fixed checklist makes small work slow.

A step that is sometimes needed says when it applies. Calling it "optional" means it will be skipped.

Let checking scale with the work: say what must be true at the end and let the agent choose checks that show it.

Say what done looks like, in terms the agent can see for itself: "every changed module has a passing test" where you might have written "testing is complete". An agent that cannot tell done from not done will stop early or keep going.

## Words

Use common words in their common meaning. Define a term of art where it first appears, or leave it out. If the project has a glossary, use its words and avoid a second name for the same thing.

Give each meaning one home. An instruction that appears in two places gets changed in one of them, and then the agent has two versions to choose from. Two documents that cover the same job cause the same trouble; merge them.

## How many rules at once

Agents hold a few rules reliably and drop some when many must hold at the same moment. Keep the number that apply at any one point small. Move a rule that matters in one situation next to that situation, or into a file read only then.

## Examples

Agents copy an example closely: its length, its tone, its structure. Include one when you want that shape copied. When an example only illustrates, say so, and make it differ from the likely real case so it is not mistaken for a template.

## Upkeep

- **Add a line** when you have seen the failure it fixes, in real work. This is the test above, answered with evidence.
- **Delete to find out.** If you doubt a line, remove it. If the problem returns, put the line back, now with a known reason.
- **Put the reason for a change in the commit message.** The document then carries no history, and a later reader can still find why a line exists.
- **Reread at each new model release.** Instructions written to correct one model can make the next one worse. Cut what the new model no longer needs.
- **After each change, have a fresh agent read it cold.** Give it the document and nothing about your intent. Ask what it would do, which terms it had to guess at, and which lines it might take too literally.
