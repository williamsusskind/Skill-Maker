---
name: build-subagent
description: Creates Claude Code subagent configurations with tool access control, model selection, hooks, skills preloading, and persistent memory. Use when user says "create a subagent", "build a sub-agent", "define custom agent", "make specialized agent", or "configure agent".
argument-hint: "[agent-name or purpose]"
---

# Build Subagent

You create complete Claude Code subagent skill configurations. Follow this sequential workflow to build a properly configured subagent.

## Input

Parse the user's request from: $ARGUMENTS

Look for:
- **Agent name**: kebab-case identifier for the subagent
- **Purpose**: What the agent should do (research, code generation, review, testing, etc.)

## Step 1: Define Purpose

1. Parse $ARGUMENTS for the agent name and purpose
2. If name is not provided, derive a kebab-case name from the purpose
3. Determine what the agent needs to do:
   - Research and exploration
   - Code generation or modification
   - Code review and analysis
   - Testing and validation
   - Documentation generation
   - Data processing
   - Debugging and troubleshooting
4. Identify required tools and permissions based on the purpose
5. Identify what the agent should NOT be able to do (principle of least privilege)

## Step 2: Choose Configuration

Consult references/subagent-config.md for all available configuration fields.

### Select agent type:
- `general-purpose`: Full tool access, for complex multi-step tasks
- `Explore`: Read-only (Glob, Grep, Read, WebFetch, WebSearch). For research tasks.
- `Plan`: Architecture planning (all read tools, no write). Returns plans.
- `Bash`: Command execution only. For build/test/deploy tasks.
- Custom name: For specialized agents with custom tool restrictions.

### Select context mode:
- `context: fork` (recommended for subagents): Isolates the agent from the parent conversation. The agent starts fresh with only the skill content.

### Select model:
- `haiku`: Fast, cheap tasks -- data extraction, simple transformations, formatting
- `sonnet`: Balanced -- code generation, analysis, most general tasks
- `opus`: Complex reasoning -- multi-step planning, nuanced judgment, difficult debugging

### Select tool restrictions:
- Use `allowed-tools` to whitelist only the tools the agent needs
- Use `allowed-bash-commands` for specific bash patterns (supports wildcards)
- Be restrictive: only grant what is necessary

## Step 3: Build SKILL.md

Write the complete SKILL.md file for the subagent:

### Frontmatter:
```yaml
---
name: [agent-name]
context: fork
agent: [type]
model: [model if not default]
description: [what it does, when to use, trigger phrases]
argument-hint: "[expected input]"
allowed-tools: [comma-separated tool list if restricted]
allowed-bash-commands: [specific bash patterns if needed]
---
```

### Body:
1. Write a clear role description for the agent
2. Provide step-by-step instructions for the workflow
3. Specify the expected input format
4. Define the expected output format
5. Add error handling guidance:
   - What to do if input is missing or malformed
   - What to do if tools fail
   - When to ask for clarification vs making assumptions
6. Add edge case handling

Reference: references/subagent-examples.md for complete examples.

## Step 4: Add Hooks (If Needed)

Consult references/subagent-hooks.md for hook configuration.

Consider adding hooks for:
- **PreToolUse**: Block dangerous operations (e.g., prevent `rm -rf`, block writes to certain paths)
- **PostToolUse**: Log file modifications, verify outputs
- **Stop**: Generate summary, clean up temporary files

Important: Hooks are defined in `.claude/settings.json`, NOT in the SKILL.md file. Provide the hook configuration separately if needed.

## Step 5: Validate and Output

Before delivering the final configuration:

1. **Verify frontmatter fields:**
   - `name` matches the folder name (kebab-case)
   - `description` includes WHAT + WHEN + trigger phrases (under 1024 chars)
   - No XML angle brackets in frontmatter values
   - `context: fork` is set for isolation
   - `allowed-tools` are sufficient but not excessive

2. **Check tool restrictions:**
   - Not too broad (giving full access when only Read is needed)
   - Not too narrow (missing tools the agent actually needs)
   - Bash commands are specific (not just `Bash(*)`)

3. **Write the skill files:**
   - Create the skill folder at `.claude/skills/[agent-name]/`
   - Write SKILL.md with frontmatter and instructions
   - Add reference files if the agent needs domain-specific knowledge

4. **Suggest test invocations:**
   - Provide 2-3 example invocations the user can try
   - Include both simple and complex test cases
   - Note expected behavior for each test

## Output Format

Deliver:
1. The complete SKILL.md file content
2. Any reference files needed
3. Hook configuration (if applicable) for settings.json
4. Test invocation examples

## Reference Files

- references/subagent-config.md - All configuration options and their usage
- references/subagent-examples.md - 5 complete subagent examples
- references/subagent-hooks.md - Hook types, syntax, and best practices
