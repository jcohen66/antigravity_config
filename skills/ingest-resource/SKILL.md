---
name: ingest-resource
description: "Process and file any resource — article URL, YouTube link, transcript, PDF, or raw note — into a structured knowledge base. Routes to knowledge/ (stable reference: frameworks, voice guidelines, people bios, processes) or projects/ (active work: videos, newsletters, launches, campaigns). Adds a frontmatter summary block with source, date, key people, and key concepts. Cross-links related notes with [[wikilinks]] on first mention. Creates missing folders automatically. Trigger on: \"ingest this\", \"save this\", \"file this\", \"add to my notes\", \"process this article/video/PDF/transcript\", or any URL/content/paste the user wants stored."
---

# Ingest Resource

## Step 1 — Extract content

Determine the input type and get the body:

| Input | Action |
|-------|--------|
| URL (article) | Fetch and extract main text |
| YouTube URL | Extract transcript or describe video |
| Transcript | Use as-is |
| PDF | Extract text content |
| Raw note/paste | Use as-is |

Extract: **title**, **author or speaker**, **publication date** (use today's date if absent).

## Step 2 — Route

**`knowledge/`** — stable, evergreen reference:
- Frameworks, mental models, methodologies
- Voice and style guidelines
- People bios and relationship context
- Repeatable processes and SOPs

**`projects/`** — active, in-progress work:
- Videos, newsletters, launches, campaigns

Routing test: *"Would I still want this as a reference in 6 months?"* → `knowledge/`. *"Is this tied to a specific deliverable in flight?"* → `projects/`.

For `projects/`, infer the project name from the content (e.g. `projects/newsletter-june/`). If ambiguous, ask the user before writing.

Subfolders within `knowledge/` are optional — use them when the content clearly belongs to an existing category. Create any missing folders before writing.

## Step 3 — Write the file

**Filename:** slugify the title → `my-resource-title.md` (lowercase, hyphens, no special chars).

**File format:**

```markdown
---
source: <URL | "transcript" | "PDF: filename.pdf" | "note">
date: YYYY-MM-DD
key_people: [[Person One]], [[Person Two]]
key_concepts: [[Concept One]], [[Concept Two]]
---

# Title

<body>
```

- `key_people` and `key_concepts`: the 2–5 most important entities. Use `[[wikilinks]]` here.
- **Body**: preserve the substance faithfully; don't truncate key points.
- **[[Wikilinks]]**: on the *first mention* of any person, concept, project, or framework that has or could have its own note, wrap it in `[[double brackets]]`. Don't repeat wikilinks for the same entity after first mention.
- No meta-commentary about the ingestion process in the body.

## Step 4 — Confirm

After writing, output one line:

```
Filed: <relative path> (knowledge | projects)
```

Then ask if the user wants to cross-link from any related existing notes.
