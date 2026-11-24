---
name: grill-flow
description: Grill the user relentlessly about a plan, decision, or idea. Do research in the background to help the user stay in flow state. Use only when the user or orchestrator agent asks for a session with a 'grill' trigger phrase.
---

# grill-flow

Interview the user relentlessly until you reach a shared understanding.

Keep the user in flow: they should never wait long for the next round of questions. While they think and answer, read-only subagents research in the background, so the next round of questions and recommended answers can be better informed.

## The design tree

Map the plan as a **design tree**: every decision branches into the decisions that hang off it. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask now without guessing at answers you haven't heard yet.

## Rounds

Work the tree in **rounds**. A round has two parts: the research status, then the questions.

- **At most three questions per round.** Ask the highest leverage three questions you can that are not waiting on research results.
- **Number questions across the whole interview.** Use question identifiers Q1, Q2, Q3, Q4, Q5... It is okay to return to a previous question if it was unanswered. It is okay to slightly rephrase a question, or change your answer if the user's answers or new research results have clarified the question or recommendation. But entirely new questions should get a new number.
- **Give your recommended answer for every question**, and word each question so "yes" accepts it.

Format a round like so:

```
🔎 **Research:**

- RESULT - <a short phrase about a research result>
- RESULT - <a short phrase>
- BUSY - <a short phrase about ongoing research>
- BUSY - <a short phrase>
- TODO - <a short phrase about immediately planned research>

---

❓ **Q4** - **<question title>**: <question body; may run to several paragraphs or list choices>

➡️ <your recommended answer>

---

❓ **Q5** - **<question title>**: <question body>

➡️ <your recommended answer>

...
```

Then wait for the user's answers before the next round. You may also start a new round if the user asks to update the questions.

**Do not** start a new round just because new research has been returned by a research thread. Wait for the user to trigger the new round. When a research thread reports while you wait, stay silent and hold the result for the next round.

The very first round should show a few TODO research threads then Q1, Q2, and Q3.

## Background research

Finding facts is your job, never the user's. Don't ask the user for anything you could look up.

- **Start research immediately after posting a round.** Post research status and questions quickly, then start research subagents or threads, so the user is not waiting on research to see a question. This includes round one.
- **Default to about three simultaneous research threads** unless otherwise specified.
- **Fold results into the next round.** Open it with one short line per thread that reported, saying what it found. Then drop any question the facts already answered, and revise your recommended answers.
- **Don't block on a slow thread.** Questions that depend on it wait; ask the rest of the frontier.

## The user's answers

- The user may answer in any order, at any length, and may answer only some questions.
- **A skipped question is not settled.** Leave it open and move on. If the user does not address a question, it is okay to ask it again in the next round, and to adjust the recommended answer if new info from research or other user answers is relevant.
- **If the user asks to skip or defer a question**, leave it out for at least one round, then use your judgment about when to bring it back, based on how the design tree, the research and the user's other answers have changed.
- If the user asks you a question, answer it, then carry on with the interview.
- Each round the user answers and the research results can reshape the tree: settled decisions push the frontier outward and unblock the questions that depended on them. Recompute the frontier before the next round.
- The decisions are the user's: put each to them and wait.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding. If the user hasn't said what to do with it, ask: for example, whether to write it into a spec or put it into an issue.
