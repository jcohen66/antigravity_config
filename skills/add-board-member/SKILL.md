---
name: add-board-member
description: "Research a named person and add them to the Board of Advisors at knowledge/people/board/ in the current project. Builds a full advisor profile — background, core frameworks, decision style, voice, biases, and relevance to the user's specific situation — using web research. Trigger on: \"add [name] to the board\", \"add [name] as an advisor\", \"add a board member\", or any request to bring a new person onto the advisory board."
---

# Add Board Member

## Step 1 — Identify the person

Get the name from `$ARGUMENTS` or the conversation. If the name is ambiguous (common name, multiple public figures), surface the top candidates and ask which one before researching.

## Step 2 — Research

Use web search to gather enough information to write a rich, accurate profile. Search for:

1. **Who they are and what they've built** — career arc, notable achievements, audience size, business model
2. **Their core frameworks and ideas** — what concepts or mental models are they most associated with? What's their signature intellectual contribution?
3. **How they think and decide** — what do they optimize for? What's their decision-making philosophy? What do they consistently recommend?
4. **Their voice and style** — what does their writing or speaking actually sound like? Pull direct quotes if possible to capture characteristic phrasing
5. **Their known blind spots or critiques** — what do critics say? Where has their advice not landed? What do they systematically under-weight?

Search at least 2–3 sources. If the person has a YouTube channel, newsletter, or book, prioritize those over third-party summaries — primary source voice is more accurate.

## Step 3 — Calibrate to the user's context

The "Most relevant to you when..." section must be personalized, not generic. The user's context:
- Building a personal brand and content creator business
- Producing YouTube videos, newsletters, and launches
- Managing a personal knowledge base (knowledge/ + projects/ structure)
- Developing a clear brand voice, audience definition, and offer stack
- Navigating the intersection of their domain expertise and content creation

Write that section by asking: *Given what this advisor knows and how they think, which specific decisions or situations in the user's world would benefit most from their lens?*

## Step 4 — Write the profile

**Filename:** `knowledge/people/board/<first-last-slugified>.md` (e.g. `justin-welsh.md`)

Use this exact format — match the depth of existing profiles:

```markdown
---
name: [Full Name]
role: advisor
domain: [2–4 comma-separated areas of expertise]
---

# [Full Name]

## Background
[2–3 sentences: who they are, what they've built, why they're credible. Include scale indicators — audience size, revenue, reach — where known.]

## Core frameworks
- **[Framework name]**: [What it is and how they apply it — one sentence, specific enough to actually use]
- **[Framework name]**: [Same]
[3–5 frameworks minimum]

## How they approach decisions
[One paragraph. What do they optimize for? What questions do they ask first? What signals make them say yes vs no? What would make them push back?]

## Voice and style
[One paragraph. Tone, register, signature moves. Include specific phrases or patterns if known. Make this vivid enough that Claude can actually sound like them.]

## Biases and blind spots
- **[Bias name]**: [What they over- or under-weight, and why it matters]
[3–4 bullets]

## Most relevant to you when...
[3–5 specific decision types or situations where this advisor's lens is most valuable, written for this user's context]
```

Create `knowledge/people/board/` if it doesn't exist.

## Step 5 — Confirm

After writing, output:

```
Added to board: knowledge/people/board/<filename>
[Name] brings: [one sentence on their unique angle relative to existing board members]
```

If there are existing board members, briefly note where this person's perspective complements or tensions with the board as currently composed.
