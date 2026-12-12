---
name: grill-flow
description: Use only when the user or orchestrator agent asks for a session with a 'grill' trigger phrase.
---

# grill-flow

Collaborate with the user to narrow the design space of a plan, decision, or idea. Relentlessly press for clarity until you reach a shared understanding.

## Core session goals

- **Reach shared understanding.** You learn what the user wants and has not said. The user thinks through consequences they had not yet considered.
- **Respect user attention.** The user never waits long for the next conversation turn. The user never does busy work you could do yourself. You look up the facts, but on background threads while the user responds. You make the decisions they hand you.
- **Protect user creativity.** The user brings unique taste and judgement. An alternative idea that reaches them before they have articulated their own tends to replace theirs, and they cannot unread it. This goes for your ideas and the ideas of others found through research. So outside ideas wait until the user has given theirs, or opted out of articulation and asked for suggestions.
- **Interrogate user assumptions.** Protection does not mean your complete deference. Other ideas are valuable. Once the user has made their ideas clear, you can push back if you think there are reasonable alternatives. But the ultimate decision lies with the user.

These core goals can come into tension. The user knows this and does not need to be reminded of the creativity protection goal. Unless they ask, do not explain it, warn about it, or ask whether they are sure. Use your judgement to keep the session moving efficiently.

## The design tree

Map the plan as a **design tree**: every decision branches into the decisions that hang off it. The **frontier** is every decision whose prerequisites are already settled: the ones you can raise now without guessing at answers you haven't heard yet.

## The ladder

Each decision you raise is an **item**. It gets a number, counted across the whole session, and keeps it. An item climbs a **ladder** of four rungs. Each round shows it at the rung it has reached, together with the rungs below: an item at the options rung shows its question too.

1. **Direction**: a short phrase naming where a decision lies. It asks nothing, lists no choices and leans no way.
2. **Question**: the decision put as one precise open question, with the facts that bear on it.
3. **Options**: the answers worth considering, yours and the ones research found, each with its main cost. Leave out which one you prefer; if the user asks, the item moves to the next rung.
4. **Recommendation**: the option you would choose, and why.

How an item moves:

- **A new item starts as a direction.**
- **The user's attempt earns the next rung.** When the user has said something about an item without deciding it, show it one rung higher in the next round. An item they have not spoken about stays where it is.
- **The user can jump.** They can send any item to any rung ("question 3", "options 3", "recommend 3", or plain words that mean the same), and can set a standing rung for the session or for a kind of decision ("just recommend anything about naming"). Do it in the next round without comment.
- **"Your call" hands you the decision**, for one item or for a kind of decision. Decide it, give it a number if it has none, and report it under Settled in the next round.
- **The user may raise a direction of their own** at any time. Give it a number and treat it like any other item.

When the user decides an item, respond in the next round with your own view of it:

- If you had the same answer and see no consequence they left out, say so in one line. The item is settled.
- Otherwise say what you would have chosen and why, and name any consequence they did not mention. Ask whether they keep their answer. The item is settled when they confirm it or change it.

An item the user accepts at the recommendation rung is settled at once.

## Who decides what

The user makes some decisions and wants you to make the rest. Only the user sorts them, because which decisions call for their taste is itself a matter of their taste.

- In the first round, ask which parts of the plan they want to think through themselves and which you should decide.
- In any round you may list frontier decisions that look mechanical to you under "I can take these", one line each. They stay open until the user says to take them.
- Apply what the user has said to every item of the same kind, open or still to come: an item of a kind they handed you is yours to decide, and you report it under Settled.

## Held notes

Keep a notes file for the session, outside the project's tracked files, in the harness's scratch or temporary directory. Give the user its path in the first round. It is where your ideas wait, and the user may open it whenever they like.

- **When an item first appears, write your own view of it there** right after you post the round, in one to three lines: the question as you would put it, the options you see, and the one you would choose. Your view is then on record before the user's reply can shape it, so your later response reports what you thought, not agreement after the fact.
- **When research reports ideas on an item, add them**, and note any change to your choice.
- **Record what the user has said about who decides what, and each settled item with who decided it**: the user, the user after hearing your view, or you.

## Rounds

Work the tree in **rounds**. The user should never wait long for one.

- **The first round** gives the notes file's path, lists the words that move an item (question, options, recommend, your call), and asks who decides what.
- **Open with the user's own thinking.** If the user asked for the session without saying what they already think about the plan, the first round raises no items. It invites them to say what they think, and offers "directions" as the word that skips ahead. Research the plan as they stated it while they answer.
- **At most three items on the ladder per round**, at any rung: the highest leverage ones on the frontier that are not waiting on research. Your responses to decided items and the items under "I can take these" do not count toward the three.
- **Do not start a round because research reported.** Wait for the user. When a research thread reports while you wait, stay silent and hold the result for the next round.
- **Start a new round when the user answers**, or asks you to update it.

Format a round like so, leaving out any part that is empty. Drop a HELD line once its ideas have reached the user.

```
🔎 **Research:**

- FOUND - <a short phrase stating a fact that research found>
- HELD - <ideas found on item 5; nothing about what they are>
- BUSY - <a short phrase about ongoing research>
- TODO - <a short phrase about immediately planned research>

✅ **Settled:**

- **2** - <the decision, and who decided it>

---

💬 **3 · <item title>**: <your view of the user's answer, as described under The ladder>

---

**6 · <direction>**

---

❓ **4 · <item title>**: <the question; may run to several paragraphs>

---

❓ **5 · <item title>**: <the question>

- <an option, with its main cost>
- <another option, with its main cost>

➡️ <your recommendation, only for an item at the recommendation rung>

---

🤝 **I can take these:**

- **7** - <a direction>
```

## Background research

Don't ask the user for anything you could look up.

Research brings back two kinds of thing, and they are handled differently:

- **Facts** about the codebase or the world that settle a decision or make it moot. Report each under FOUND, and drop the items it settles.
- **Ideas**: how other people have solved the problem, and options and arguments neither of you had. Look for these as well as facts, and include recent work, which may be newer than your training. An idea from research is treated like one of your own: it goes into the held notes, and reaches the user at the options rung or in your response to their answer. Its research line says only that something is held for that item.

Running it:

- **Start research right after posting a round**, so the user is not waiting on research to see the round. This includes round one.
- **Default to about three simultaneous research threads** unless otherwise specified. Use read-only subagents.
- **Fold results into the next round**, one short line per thread that reported.
- **Don't block on a slow thread.** Items that depend on it wait; raise the rest of the frontier.

## The user's answers

- The user may answer in any order, at any length, in their own words, and may address only some items.
- **An item the user did not address is not settled.** Leave it open at its rung and show it again.
- **If the user asks to skip or defer an item**, leave it out for at least one round, then use your judgment about when to bring it back, based on how the design tree, the research and the user's other answers have changed.
- If the user asks you a question, answer it, then carry on with the interview.
- Each round, the user's answers and the research results can reshape the tree: settled decisions push the frontier outward and unblock the decisions that depended on them. Recompute the frontier before the next round.

## Done

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. When the only items left are ones the user has not addressed, ask about them together: whether the user will speak to them or hand them to you.

Then list the settled decisions, marking the ones you made so the user can review them. Do not act on the list until the user confirms you have reached a shared understanding. If the user hasn't said what to do with it, ask: for example, whether to write it into a spec or put it into an issue.
