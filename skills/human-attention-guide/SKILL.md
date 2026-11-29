---
name: human-attention-guide
description: How to lay out text that a person will read and an agent may also use, such as a pull request, an issue or a final report. Read when writing one of those, or when a brief or another skill names it.
---

# human-attention-guide

Reference for writing text a person reads: a pull request body, an issue, a spec, a final report. It has no steps of its own.

An agent works well from a great deal of detail. A person facing the same detail sees a wall of text and reads none of it. The person's attention is the scarce thing, so the text is laid out in two parts.

## On top: what the person needs

Start with a short summary written for the person, and put first whatever they must act on or decide. A reader who stops after the summary should know what happened, whether it worked, and what is asked of them.

- Use plain sentences and the project's own words for things.
- Give a warning its own line at the very top, before the summary.
- Leave out how the work went. The person wants the result.

## Below: the detail, folded away

Put the detail under the summary in collapsed sections. A person opens one when they want it, and an agent reads them all.

- Give each collapsed section a title that says what is inside, so the person can choose.
- Do not put one collapsed section inside another.
- One section per kind of detail: the trail, the evidence, notes for agents.

## How to fold

Follow the repository's or the user's own convention where there is one. Otherwise use what the platform renders:

- **GitHub and GitLab:** a `<details>` block with a `<summary>` line. Leave a blank line after the summary line so Markdown inside renders.
- **Linear:** a line of `+++` followed by the title, closed by a line of `+++`.
- **A plain file or a chat reply:** nothing folds. Use a heading for each part of the detail, and keep the summary on top.
