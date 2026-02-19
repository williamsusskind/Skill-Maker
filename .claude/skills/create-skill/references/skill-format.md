# SKILL.md Format Reference

## File Structure

```
skill-name/
├── SKILL.md           # Required - main instructions
├── references/        # Optional - docs loaded on demand
│   ├── api-guide.md
│   └── examples.md
├── templates/         # Optional - output templates
│   └── output.md
├── scripts/           # Optional - executable code
│   └── validate.sh
└── assets/            # Optional - fonts, icons, etc.
```

## YAML Frontmatter Fields

### Required

| Field         | Rules                                                    |
|---------------|----------------------------------------------------------|
| `name`        | kebab-case, lowercase+numbers+hyphens, max 64 chars     |
| `description` | WHAT + WHEN + triggers, max 1024 chars, no XML brackets  |

### Optional (Claude Code extensions)

| Field                      | Default   | Purpose                                              |
|----------------------------|-----------|------------------------------------------------------|
| `disable-model-invocation` | `false`   | `true` = only user can invoke via `/name`            |
| `user-invocable`           | `true`    | `false` = hidden from `/` menu, model-only           |
| `allowed-tools`            | all       | Comma-separated tool whitelist when skill is active  |
| `model`                    | inherit   | `haiku`, `sonnet`, `opus`, or `inherit`              |
| `context`                  | inline    | `fork` = run in isolated subagent context            |
| `agent`                    | general   | Subagent type when `context: fork` (`Explore`, etc.) |
| `argument-hint`            | none      | Autocomplete hint: `[filename]`, `[issue-number]`    |
| `hooks`                    | none      | Lifecycle hooks scoped to this skill                 |

### Optional (Agent Skills standard)

| Field           | Purpose                                         |
|-----------------|-------------------------------------------------|
| `license`       | Open source license: `MIT`, `Apache-2.0`        |
| `compatibility` | Environment requirements (1-500 chars)           |
| `metadata`      | Custom key-value pairs (author, version, etc.)   |

## Description Writing Guide

### Structure
```
[What it does] + [When to use it] + [Key capabilities]
```

### Good Examples
```yaml
# Specific with trigger phrases
description: Analyzes test failures and suggests fixes. Use when tests fail, user says "debug tests", "fix failing tests", or pastes test output.

# Clear scope with negative triggers
description: Advanced data analysis for CSV files. Use for statistical modeling, regression, clustering. Do NOT use for simple data exploration.

# MCP-enhanced workflow
description: Manages Linear sprint workflows including task creation and status tracking. Use when user mentions "sprint", "Linear tasks", or "create tickets". Requires Linear MCP.
```

### Bad Examples
```yaml
# Too vague - won't trigger correctly
description: Helps with projects.

# No trigger phrases - Claude can't decide when to load
description: Creates sophisticated multi-page documentation systems.

# Too technical, no user-facing language
description: Implements the Project entity model with hierarchical relationships.
```

## String Substitutions

| Variable               | Description                                    |
|------------------------|------------------------------------------------|
| `$ARGUMENTS`           | All arguments passed to the skill              |
| `$ARGUMENTS[N]` / `$N`| Specific argument by 0-based index             |
| `${CLAUDE_SESSION_ID}` | Current session ID                             |

**Important:** `argument-hint` and `$ARGUMENTS` must be used together. If `argument-hint` is in frontmatter, the body must reference `$ARGUMENTS`. If the body uses `$ARGUMENTS`, frontmatter must include `argument-hint`.

## Dynamic Context Injection

Use `!`command`` to run shell commands before skill content is sent to Claude:

```yaml
---
name: pr-summary
context: fork
agent: Explore
---

## Context
- PR diff: !`gh pr diff`
- Changed files: !`gh pr diff --name-only`

Summarize this pull request.
```

The commands execute first; their output replaces the placeholder.

## Invocation Behavior Matrix

| Frontmatter                      | User invokes | Claude invokes | Context loading                      |
|----------------------------------|--------------|----------------|--------------------------------------|
| (default)                        | Yes          | Yes            | Description always; body when invoked|
| `disable-model-invocation: true` | Yes          | No             | Not in context until user invokes    |
| `user-invocable: false`          | No           | Yes            | Description always; body when invoked|

## Skill Locations

| Location   | Path                                     | Scope                    |
|------------|------------------------------------------|--------------------------|
| Personal   | `~/.claude/skills/<name>/SKILL.md`       | All your projects        |
| Project    | `.claude/skills/<name>/SKILL.md`         | This project only        |
| Plugin     | `<plugin>/skills/<name>/SKILL.md`        | Where plugin is enabled  |
| Enterprise | Managed settings                          | All org users            |

Higher priority wins when names conflict: Enterprise > Personal > Project.
