# Skill Review Mode

Improve an existing skill using the current conversation as evidence of what worked, what didn't, and what's missing.

## Step 1 — Identify the skill

Determine which skill is under review:
- User named it explicitly → use that
- The conversation involved Claude invoking a skill → identify which one from the invocation header
- Unclear → ask "Which skill should we improve?"

Read the skill's SKILL.md (and any references files that were loaded).

## Step 2 — Extract feedback signals from the conversation

Scan the conversation for:

| Signal | Examples |
|---|---|
| **Correction** | "don't do X", "stop doing Y", "that's wrong" |
| **Gap** | user had to provide something the skill should have known |
| **Confirmation** | "yes exactly", user accepted an unusual choice without pushback |
| **Pivot** | Claude went one direction, user redirected |
| **Repeated clarification** | user had to re-explain something already implicit |

For each signal, note: what happened, what the skill currently says (or doesn't), and what should change.

## Step 3 — Propose changes

Present a concise diff-style summary before touching any files:

```
ADD to [section]: <what and why>
REMOVE from [section]: <what and why>
REWORD [section]: <current text> → <proposed text>
```

Limit to changes directly supported by conversation evidence. Don't speculate beyond what the session revealed.

Wait for the user to confirm, adjust, or reject before writing.

## Step 4 — Apply

Edit the skill file(s) in place. Match the existing style and structure.

After editing, output:
```
Skill updated: <skill-name>/SKILL.md — X changes applied.
```
