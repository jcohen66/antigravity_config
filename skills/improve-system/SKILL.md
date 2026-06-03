---
name: improve-system
description: "Maintain and improve the personal knowledge base and skill library. Five modes — pick from context, ask if unclear. Audit: scan for stale, conflicting, or duplicate notes. Skill Review: improve a skill based on recent conversation. Experience: capture a story, win, or lesson just shared. Historical Review: mine recent Claude Code sessions for missed learnings. Foundation: fill in missing foundational content (brand, audience, offers). Trigger on: \"improve-system\", \"audit my notes\", \"review this skill\", \"capture this win/story/lesson\", \"mine my sessions\", \"fill in my foundation\", or any request to maintain or improve the knowledge/skill system."
---

# Improve System

## Mode Detection

| If the user… | Mode |
|---|---|
| Says "audit", asks about stale/duplicate/conflicting notes | **Audit** |
| References a skill or the conversation involves skill corrections/feedback | **Skill Review** |
| Just shared a story, win, or lesson ("capture this", "log this") | **Experience** |
| Says "mine my sessions", "what did we miss", asks about past conversations | **Historical Review** |
| Identifies a gap in brand, audience, or offer documentation | **Foundation** |

If two modes could apply, ask. If the user explicitly names a mode, use it.

---

## Modes

### Audit
Scan the knowledge base for quality issues. See [references/audit.md](references/audit.md).

### Skill Review
Improve a skill using this conversation as evidence. See [references/skill-review.md](references/skill-review.md).

### Experience
Capture what the user just shared as a structured knowledge note. See [references/experience.md](references/experience.md).

### Historical Review
Mine recent Claude Code session transcripts for missed learnings. See [references/historical-review.md](references/historical-review.md).

### Foundation
Identify and fill gaps in core foundational content. See [references/foundation.md](references/foundation.md).
