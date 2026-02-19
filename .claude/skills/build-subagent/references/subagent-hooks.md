# Claude Code Hooks for Subagents

Hooks allow you to run custom commands before or after tool executions and when an agent stops. They provide validation, logging, and safety guardrails.

## Hook Types

### PreToolUse
Runs **before** a tool executes. Can block or modify the execution.

- **Purpose**: Validate inputs, prevent dangerous operations, require confirmation
- **Timing**: After Claude decides to use a tool, before it runs
- **Blocking**: If the hook command exits with a non-zero status, the tool call is blocked

### PostToolUse
Runs **after** a tool executes. For logging, validation, and follow-up actions.

- **Purpose**: Log changes, verify outputs, trigger notifications
- **Timing**: After the tool completes successfully
- **Non-blocking**: PostToolUse hooks do not affect the tool result

### Stop
Runs when the agent completes its task and stops.

- **Purpose**: Cleanup, summary generation, notification
- **Timing**: After the agent's final response
- **Non-blocking**: Does not affect the agent's output

## Matcher Syntax

Matchers determine which tool invocations trigger a hook.

### Match by tool name:
```
"matcher": "Write"       # Matches all Write tool calls
"matcher": "Edit"        # Matches all Edit tool calls
"matcher": "Bash"        # Matches all Bash tool calls
```

### Match by tool with arguments:
```
"matcher": "Bash(git *)"       # Matches Bash calls running git commands
"matcher": "Bash(npm test)"    # Matches only "npm test" (exact)
"matcher": "Bash(rm *)"        # Matches Bash calls running rm commands
"matcher": "Bash(python *)"    # Matches Bash calls running python
```

### Wildcard matching:
```
"matcher": "*"                  # Matches ALL tool calls
"matcher": "Bash(*)"           # Matches all Bash calls (same as "Bash")
```

## Hook Configuration

Hooks are defined in settings files, NOT in SKILL.md files.

### Project-level hooks: `.claude/settings.json`
### User-level hooks: `~/.claude/settings.json`

### Configuration format:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "TOOL_MATCHER",
        "command": "SHELL_COMMAND"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "TOOL_MATCHER",
        "command": "SHELL_COMMAND"
      }
    ],
    "Stop": [
      {
        "command": "SHELL_COMMAND"
      }
    ]
  }
}
```

## Environment Variables in Hooks

Hook commands have access to these environment variables:

| Variable | Available In | Description |
|----------|-------------|-------------|
| `$TOOL_NAME` | PreToolUse, PostToolUse | Name of the tool being used |
| `$TOOL_INPUT` | PreToolUse, PostToolUse | JSON string of tool input |
| `$TOOL_OUTPUT` | PostToolUse | JSON string of tool output |
| `$TOOL_INPUT_PATH` | PreToolUse, PostToolUse (Write/Edit) | File path being modified |

## Complete Examples

### Example 1: Block Destructive Commands

Prevent accidental deletion of important files:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash(rm *)",
        "command": "echo 'BLOCKED: rm commands are not allowed' && exit 1"
      },
      {
        "matcher": "Bash(git push --force*)",
        "command": "echo 'BLOCKED: force push is not allowed' && exit 1"
      },
      {
        "matcher": "Bash(git reset --hard*)",
        "command": "echo 'BLOCKED: hard reset is not allowed' && exit 1"
      }
    ]
  }
}
```

### Example 2: Audit Logging

Log all file modifications to an audit file:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "command": "echo \"$(date -u +%Y-%m-%dT%H:%M:%SZ) WRITE $TOOL_INPUT_PATH\" >> .claude/audit.log"
      },
      {
        "matcher": "Edit",
        "command": "echo \"$(date -u +%Y-%m-%dT%H:%M:%SZ) EDIT $TOOL_INPUT_PATH\" >> .claude/audit.log"
      },
      {
        "matcher": "Bash",
        "command": "echo \"$(date -u +%Y-%m-%dT%H:%M:%SZ) BASH $TOOL_INPUT\" >> .claude/audit.log"
      }
    ]
  }
}
```

### Example 3: Protected Paths

Prevent modifications to specific directories:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "echo $TOOL_INPUT_PATH | grep -q '^src/core/' && echo 'BLOCKED: src/core/ is protected' && exit 1 || true"
      },
      {
        "matcher": "Edit",
        "command": "echo $TOOL_INPUT_PATH | grep -q '^src/core/' && echo 'BLOCKED: src/core/ is protected' && exit 1 || true"
      }
    ]
  }
}
```

### Example 4: Auto-Format on Write

Run a formatter after any file is written:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "command": "npx prettier --write $TOOL_INPUT_PATH 2>/dev/null || true"
      },
      {
        "matcher": "Edit",
        "command": "npx prettier --write $TOOL_INPUT_PATH 2>/dev/null || true"
      }
    ]
  }
}
```

### Example 5: Completion Notification

Send a notification when the agent finishes:

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "echo 'Agent completed at' $(date) >> .claude/agent-log.txt"
      }
    ]
  }
}
```

## Best Practices

### Do:
- **Use PreToolUse to prevent dangerous operations** - It is much better to block a destructive command than to recover from it
- **Keep hook scripts fast** - They block execution while running. Aim for under 1 second.
- **Test hooks in isolation** - Run the hook command manually before adding it to settings
- **Use exit 1 to block** in PreToolUse hooks - Any non-zero exit code blocks the tool
- **Log to files, not stdout** in PostToolUse - stdout output may be visible to the agent
- **Document hooks alongside the subagent** - When creating a subagent, note any hooks that should be configured
- **Use || true for non-critical hooks** - Prevent hook failures from breaking the workflow

### Do not:
- **Put hooks in SKILL.md** - Hooks go in settings.json only
- **Make hooks interactive** - Hooks cannot prompt for user input
- **Run slow operations in hooks** - Long-running hooks degrade the experience
- **Block too broadly** - `"matcher": "*"` on PreToolUse would block everything
- **Forget to test edge cases** - What if the file path has spaces? What if the tool input is empty?
- **Use hooks as a replacement for tool restrictions** - Use `allowed-tools` in frontmatter for access control; use hooks for validation and logging

## Combining Hooks with Subagent Skills

When building a subagent that needs hooks, deliver two things:

1. **The SKILL.md** - Contains the agent definition and instructions
2. **The hook configuration** - A JSON snippet for `.claude/settings.json`

Example delivery:

"Here is the code-reviewer subagent. Add these hooks to `.claude/settings.json` to prevent the reviewer from making changes:"

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "echo 'BLOCKED: code-reviewer is read-only' && exit 1"
      },
      {
        "matcher": "Edit",
        "command": "echo 'BLOCKED: code-reviewer is read-only' && exit 1"
      }
    ]
  }
}
```
