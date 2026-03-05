---
description: Summarises the current Linear cycle or sprint. Use when user says "summarise the current cycle", "what shipped this sprint", "standup summary", "cycle update", "what did we complete", or any request for a high-level view of the current or recent Linear cycle.
---

# linear-summarise-cycle

## What this skill does

Fetches issues from the active Linear cycle and produces a markdown summary grouped by status — suitable for standups, async updates, or cycle reviews.

## Steps

### 1. Fetch active cycle issues

Use the Linear MCP tool to get issues in the current active cycle. If no active cycle exists, try the most recently completed cycle and note this in the output.

### 2. Group by status

Group issues into three buckets:
- **Completed** — Done / Cancelled
- **In Progress** — In Progress / In Review
- **Not Started** — Todo / Backlog / Triage

### 3. Format output

```markdown
## Cycle Summary — <Cycle Name> (<start date> → <end date>)

### Completed (<N>)
- ENG-42: Fix login bug
- ENG-38: Add dark mode

### In Progress (<N>)
- ENG-51: Refactor auth middleware

### Not Started (<N>)
- ENG-55: Write onboarding docs
```

If a bucket is empty, omit it.

### 4. Add a one-line headline

After the grouped list, append:
```
<N> completed · <N> in progress · <N> not started
```

## Error handling

- No active cycle: "No active cycle found. Showing most recently completed cycle."
- Auth failure: "Linear authentication required — you may need to re-authorise via OAuth."
- Other MCP failure: surface error verbatim.
