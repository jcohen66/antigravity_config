# Foundation Mode

Identify and fill gaps in the core foundational content that everything else depends on.

## The five foundational pillars

| Pillar | What it contains | Default location |
|---|---|---|
| **Brand voice** | Tone, style, what to sound like, what to avoid | `knowledge/voice/brand-voice.md` |
| **Audience** | Who you serve, their problems, language they use | `knowledge/audience.md` |
| **Offers** | What you sell or deliver, at what level, for whom | `knowledge/offers.md` |
| **Mission / vision** | Why this work exists, where it's going | `knowledge/mission.md` |
| **Key people** | Collaborators, clients, mentors — relationship context | `knowledge/people/` |

## Step 1 — Audit what exists

Check the default locations above (and any adjacent paths). For each pillar, assess:
- **Missing**: no file exists
- **Thin**: file exists but is a stub or lacks actionable detail
- **Present**: file exists with substantive content

Report the gap map:
```
Brand voice: thin (exists but only 2 sentences)
Audience: missing
Offers: present
Mission: missing
Key people: thin (3 files, all stubs)
```

## Step 2 — Fill gaps

For each missing or thin pillar, choose one:

**A. Prompt the user** — if the content requires their input:
> "Your audience file is missing. Who is your primary audience — what do they do, what problems do they have, and what language do they use to describe those problems?"

Ask one pillar at a time. Don't ask for everything at once.

**B. Draft from context** — if enough has been said in this conversation or in existing notes to make a reasonable draft:
- Write the note, clearly marked as a draft
- End with: "Review this and let me know what to adjust."

## Step 3 — Write the note

Use the standard format:

```markdown
---
source: note
date: YYYY-MM-DD
key_concepts: [[Concept]], [[Concept]]
---

# <Pillar Title>

<Content>
```

Apply [[wikilinks]] on first mention of related concepts, people, or offers.

After writing each file:
```
Filed: knowledge/<filename> (foundation)
```

## Step 4 — Cross-link

Once foundational notes exist, they should be referenced from related notes. Flag any existing notes that should link to a newly created foundation file.
