---
description: Updates an existing Linear issue. Use when user says "update Linear issue", "mark ENG-NNN as done", "change priority of", "assign this ticket to", "add a comment to", "close this issue", or any instruction to modify an existing Linear issue's status, priority, assignee, labels, or comments.
---

# linear-update-issue

## What this skill does

Updates fields on an existing Linear issue using the Linear MCP tools. Always requires an issue identifier.

## Steps

### 1. Find the issue identifier

Look for an issue identifier in this order:
1. Explicitly provided in the user's message (e.g. `ENG-123`)
2. Visible in the current file or context (e.g. a branch name like `eng-123-fix-login`)
3. If not found: ask the user "Which issue? (provide the identifier, e.g. ENG-123)"

### 2. Identify the update

Determine what to change:
| User says | Field |
|---|---|
| "mark as done / in progress / cancelled / etc." | status |
| "change priority to urgent / high / medium / low" | priority |
| "assign to <person>" | assignee |
| "add label <name>" | label |
| "add comment <text>" | comment |

Multiple fields can be updated in one call.

### 3. Confirm before destructive changes

For **status → Cancelled/Done** or **assignee changes**: present a confirmation:
```
Updating <TEAM-NNN>:
  <field>: <old value> → <new value>

Proceed?
```

For non-destructive updates (priority, labels, comments): proceed without confirmation.

### 4. Execute update

Use the Linear MCP `update_issue` or `create_comment` tool as appropriate.

### 5. Return result

```
Updated: <TEAM-NNN> — <title>
  <field> set to <new value>
```

## Error handling

- Issue not found: "Issue <ID> not found. Use linear-query-issues to search."
- Auth failure: "Linear authentication required — you may need to re-authorise via OAuth."
- Other MCP failure: surface error verbatim.
