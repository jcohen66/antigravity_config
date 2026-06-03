# Historical Review Mode

Mine recent Claude Code session transcripts for patterns that should be captured as memories, skill improvements, or foundation content.

## Step 1 — Find session files

Session transcripts live under `~/.claude/projects/`. Each project folder contains `.jsonl` files — one per session.

On Windows: `C:\Users\<username>\.claude\projects\`
On macOS/Linux: `~/.claude/projects/`

List recent sessions (sort by modified date, take the 5–10 most recent). Ask the user how far back to look if scope is unclear.

## Step 2 — Scan for patterns

For each session file, scan the assistant + user turns for:

| Pattern | What to look for |
|---|---|
| **Repeated question** | User asked the same thing Claude should already know |
| **Correction** | User redirected Claude ("no, not that", "stop doing X") |
| **Provided context** | User had to supply information that should be in memory or a skill |
| **Missed opportunity** | A story, win, or lesson mentioned in passing but never captured |
| **Stale assumption** | Claude referenced something outdated (wrong project name, old process) |
| **Skill gap** | A task Claude handled poorly that a skill could improve |

## Step 3 — Surface findings

Group findings by type. For each one:

```
[TYPE] Session: <date or filename>
  Observed: <what happened>
  Suggested action: <save memory | update skill X | capture as experience | add foundation note>
```

Cap at 10 findings. Note if more exist.

## Step 4 — Act on selections

Ask: "Which of these should I handle now?"

For each selected finding, route to the appropriate mode:
- Memory → write to `~/.claude/projects/<project>/memory/`
- Skill update → switch to **Skill Review** mode for that skill
- Experience → switch to **Experience** mode
- Foundation gap → switch to **Foundation** mode

After acting:
```
Historical review complete: X findings captured, Y deferred.
```
