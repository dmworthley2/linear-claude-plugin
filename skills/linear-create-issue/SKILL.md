---
description: Creates a new Linear issue from context or explicit instruction. Use when user says "create a Linear issue", "file a ticket", "log this bug in Linear", "add this to Linear", or when a bug or task is identified that needs tracking. Extracts title, description, priority, and team from surrounding context.
---

# linear-create-issue

## What this skill does

Creates a Linear issue using the Linear MCP tools. Extracts as much context as possible before asking the user for anything.

## Steps

### 1. Extract context

Before prompting the user, read available context:
- Current file and any visible error messages → issue title and description
- Git diff or PR description → description body
- Any mentioned priority (urgent, high, medium, low) → priority field
- Any mentioned team name → team field

### 2. Confirm before creating

Present a summary to the user:

```
Creating Linear issue:
  Title: <extracted title>
  Description: <extracted description>
  Priority: <extracted or Medium>
  Team: <extracted or "will infer from workspace">

Proceed? (yes / edit first)
```

If priority is **Urgent**, always ask for explicit confirmation before proceeding.

If the user says "edit first", ask for each field in sequence.

### 3. Create the issue

Use the Linear MCP `create_issue` tool with the confirmed fields.

### 4. Return result

Output:
```
Created: <TEAM-NNN> — <title>
URL: <issue URL>
```

## Error handling

- If no team can be inferred and Linear MCP does not auto-assign: ask the user to specify the team name.
- If the MCP call fails with an auth error: tell the user "Linear authentication required — you may need to re-authorise via OAuth."
- If the MCP call fails for any other reason: surface the error message verbatim.
