---
name: ask-the-board
description: "Convene the personal Board of Advisors to weigh in on a decision or question. Reads advisor profiles from knowledge/people/board/ in the current project, delivers each advisor's take in their own voice, flags where they agree and disagree, then synthesizes a clear recommendation. Trigger on: \"ask the board\", \"what would the board say\", \"get the board's take\", \"board meeting\", or any decision where the user wants multiple expert perspectives applied to their specific situation."
---

# Ask the Board

## Step 1 — Load the board

Read all `.md` files in `knowledge/people/board/` relative to the current project root.

If the directory doesn't exist or is empty:
> "No board members found at `knowledge/people/board/`. Create a profile for each advisor using the template at `knowledge/people/board/_template.md`."

Each profile contains: background, core frameworks, decision-making style, voice markers, and known biases. Read every profile before generating any responses.

## Step 2 — Understand the question

Extract from the user's message:
- **The decision or question** (restate it in one sentence to confirm framing)
- **Relevant context** already in the conversation (stakes, constraints, current situation)
- **What kind of input is needed**: strategic direction, tactical execution, go/no-go, prioritization, framing

If the question is ambiguous, restate your interpretation and proceed — don't ask for clarification unless the question is genuinely unanswerable without it.

## Step 3 — Each advisor's take

For each board member, write a response **in their voice** — using their documented frameworks, characteristic phrases, and reasoning style. Draw on their known biases and blind spots to make the voice feel real, not generic.

Format:

---

### [Advisor Name]

[2–4 paragraphs in their voice. Apply their specific frameworks to this exact situation. Sound like them, not like a neutral summary of their views.]

---

Repeat for every board member.

## Step 4 — Agreement and divergence map

After all individual takes, surface the signal:

**Where they align:**
- [Point of consensus — state what all or most advisors agree on]

**Where they diverge:**
- [Advisor A] vs [Advisor B]: [the specific tension — not just "they disagree" but what the actual tradeoff is]

Keep this section tight. One bullet per meaningful fault line. Skip false disagreements where they're saying the same thing differently.

## Step 5 — Synthesis

Give a direct recommendation. Don't hedge into "it depends." Commit to a position, integrating the board's input.

**What you should actually do:**

[3–5 sentences. Name the action, the sequencing if relevant, and the one thing to watch out for based on where the board diverged.]

Then add: **"The dissent worth sitting with:"** — one sentence capturing the strongest objection from the board that you shouldn't dismiss.
