# Audit Mode

Scan `knowledge/` and `projects/` for quality issues, then report a prioritized action list.

## Step 1 — Scan for each issue type

**Stale**
- Notes last modified > 6 months ago that reference active projects or time-sensitive guidance
- Notes whose content contradicts what you know from the current conversation (e.g. old project names, outdated offers)

**Conflicting**
- Two or more notes giving contradictory guidance on the same topic (e.g. different brand voice descriptions, conflicting process steps)
- A note in `knowledge/` that contradicts a memory file in `~/.claude/`

**Duplicate**
- Multiple notes covering the same person, concept, or topic with no meaningful differentiation
- A note whose content is fully subsumed by another

## Step 2 — Report findings

Group by issue type. For each finding:

```
[TYPE] filename.md
  Issue: <one-line description of the problem>
  Action: <archive | merge with X | update | delete>
```

Lead with the highest-impact issues. Cap the report at 10 findings to avoid overwhelming — note if more exist.

## Step 3 — Act

Ask: "Which of these should I handle now?"

For each selected item:
- **Archive**: move to `knowledge/_archive/` or `projects/_archive/`
- **Merge**: consolidate into the surviving note, preserve unique content, delete the duplicate
- **Update**: rewrite the stale section in place
- **Delete**: confirm before removing

After acting, output:
```
Audit complete: X issues resolved, Y deferred.
```
