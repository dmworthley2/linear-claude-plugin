---
description: Queries and searches Linear issues. Use when user says "show my Linear issues", "what's in my backlog", "find issues assigned to me", "search Linear for", "show issues by status", "what tickets are open", or any request to list or find Linear issues. Supports filtering by assignee, status, label, project, and free-text search.
---

# linear-query-issues

## What this skill does

Queries Linear issues using the Linear MCP tools and returns a compact markdown table.

## Steps

### 1. Determine query type

Identify which filter the user wants:
| User says | Filter |
|---|---|
| "assigned to me", "my issues" | assignee = current user |
| "by status <name>" | status = <name> |
| "by label <name>" | label = <name> |
| "in project <name>" | project = <name> |
| "search for <text>" | free-text search |
| no filter specified | assigned to me (default) |

### 2. Apply limit

Default limit: **10 results**. If user specifies `--limit N` or "show me N issues", use that value.

### 3. Execute query

Use the appropriate Linear MCP search/list tool with the identified filters and limit.

### 4. Format output

Return results as a markdown table:

```
| ID | Title | Status | Priority | Assignee |
|---|---|---|---|---|
| ENG-42 | Fix login bug | In Progress | High | @you |
```

If no results: `No issues found matching your query.`

## Error handling

- Auth failure: "Linear authentication required — you may need to re-authorise via OAuth."
- Other MCP failure: surface error verbatim.
