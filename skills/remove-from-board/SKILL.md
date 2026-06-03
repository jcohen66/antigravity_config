---
name: remove-from-board
description: "Remove a person from the Board of Advisors by deleting their profile from knowledge/people/board/ in the current project. Their opinion will no longer be included when ask-the-board is invoked. Trigger on: \"remove [name] from the board\", \"fire [name]\", \"take [name] off the board\", \"remove [name] as an advisor\"."
---

# Remove Board Member

## Step 1 — Find the profile

Get the name from `$ARGUMENTS` or the conversation.

List all `.md` files in `knowledge/people/board/` (excluding `_template.md`). Find the file whose `name:` frontmatter field matches — or whose filename is a slug of the given name. Use case-insensitive, partial matching (e.g. "Ali" matches `ali-abdaal.md`).

If no match is found:
> "No board member matching '[name]' found in knowledge/people/board/. Current board: [list names from existing files]"

If multiple files match, list them and ask which to remove before proceeding.

## Step 2 — Confirm

Before deleting, state what will be removed:
> "Remove [Full Name] from the board? This will delete knowledge/people/board/[filename] and they will no longer be consulted by ask-the-board. (yes/no)"

Wait for explicit confirmation. Do not delete without it.

## Step 3 — Delete

Delete the file. Do not archive — remove all traces.

## Step 4 — Confirm

```
Removed: [Full Name] is no longer on the board.
Remaining board: [list names of remaining members, or "Board is now empty."]
```
