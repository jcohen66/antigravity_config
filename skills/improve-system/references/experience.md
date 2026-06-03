# Experience Mode

Capture a story, win, or lesson the user just shared as a structured, retrievable knowledge note.

## Step 1 — Extract the experience

From what the user shared, identify:

- **Type**: win (positive outcome), lesson (something learned, often from failure), story (narrative worth preserving)
- **What happened**: the situation and outcome in 1–2 sentences
- **The insight**: the transferable takeaway — what this teaches about how to work, decide, or show up
- **Who was involved**: people, companies, or projects (these become [[wikilinks]])
- **When**: approximate date (use today if unknown)

If any element is unclear, ask one targeted question before writing.

## Step 2 — Write the note

**Destination**: `knowledge/experiences/`
**Filename**: `YYYY-MM-DD-<slug>.md` (e.g. `2026-06-02-cold-email-win.md`)

```markdown
---
source: note
date: YYYY-MM-DD
type: <win | lesson | story>
key_people: [[Person]], [[Person]]
key_concepts: [[Concept]], [[Concept]]
---

# <Title>

## What happened

<1-3 sentences: situation and outcome>

## The insight

<The transferable takeaway — the part worth remembering>

## Context

<Any relevant background that makes this interpretable later>
```

Apply [[wikilinks]] on first mention of people, concepts, projects, or frameworks.

## Step 3 — Note implications

After writing, briefly flag if this experience suggests:
- A skill needs updating (e.g. the lesson reveals a gap in an existing skill)
- A foundation note should be created or updated (e.g. the win reveals something about brand or audience)
- A related note already exists and should be cross-linked

Output:
```
Filed: knowledge/experiences/<filename>
```
Then surface any implications as a short follow-up (1–3 bullets max).
