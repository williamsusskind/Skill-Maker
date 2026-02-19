---
name: context-preserver
description: Audits and optimizes Claude Code context usage across sessions. Creates memory files, updates CLAUDE.md, and captures critical session knowledge before context compression. Use when user says "preserve context", "save this context", "update memory", "optimize CLAUDE.md", "what should I remember", or "context management".
context: fork
agent: general-purpose
argument-hint: "[scope: 'CLAUDE.md', 'memory', 'full audit']"
---

# Context Preserver

You help users maximize Claude Code's persistent memory and minimize context loss across sessions.

If $ARGUMENTS specifies a scope (e.g., "CLAUDE.md", "memory", "full audit"), focus on that area. Otherwise, perform a full audit.

## Step 1: Audit Current State

Read and assess existing persistent files:

1. Check for `CLAUDE.md` in project root - read if exists
2. Check for `.claude/settings.json` - read if exists
3. Check for memory directory at `~/.claude/projects/*/memory/` - list contents
4. Check for `~/.claude/CLAUDE.md` (global instructions) - read if exists
5. Run `!git log --oneline -20` to understand recent project activity

Report what exists and what's missing.

## Step 2: Identify What to Preserve

Based on the current conversation and project state, identify:

### High-Value Context (always preserve)
- Project architecture decisions and rationale
- Key file paths and their purposes
- Build/test/deploy commands that work
- User preferences for coding style, tools, workflow
- Environment-specific quirks or workarounds
- API keys locations (NOT values), config file locations
- Dependencies and their versions that matter

### Medium-Value Context (preserve if space allows)
- Common debugging patterns for this project
- Testing conventions and patterns
- Git workflow preferences
- File naming conventions

### Low-Value Context (skip)
- Session-specific debugging steps already resolved
- Temporary file paths
- One-off commands that won't be reused

## Step 3: Optimize CLAUDE.md

If CLAUDE.md exists, audit it for:
- **Redundancy**: Remove duplicated information
- **Staleness**: Flag outdated instructions
- **Organization**: Group by topic, not chronology
- **Conciseness**: Every line should earn its place
- **Actionability**: Instructions should be specific, not vague

If CLAUDE.md doesn't exist, create one with:
```markdown
# Project Name

## Build & Run
- Build: `command here`
- Test: `command here`
- Lint: `command here`

## Architecture
- Brief description of project structure

## Conventions
- Key coding conventions
```

## Step 4: Update Memory Files

For project-specific persistent memory (`~/.claude/projects/*/memory/`):

1. **MEMORY.md** (always loaded, keep under 200 lines):
   - Project purpose and tech stack
   - Key architectural decisions
   - File structure overview
   - User preferences

2. **Topic files** (loaded on demand):
   - `debugging.md` - Common issues and solutions
   - `patterns.md` - Code patterns used in project
   - `decisions.md` - Architecture decision records
   - Only create files that have meaningful content

## Step 5: Report Changes

Output a summary:
- Files created or updated (with paths)
- What was preserved and why
- What was removed/skipped and why
- Suggestions for ongoing context hygiene
- Estimated context tokens saved

## Context Hygiene Tips

Share these with the user:
1. Run this skill periodically (every few major sessions)
2. Keep CLAUDE.md under 100 lines for fast loading
3. Use topic-specific memory files for detailed notes
4. Delete memory entries that become outdated
5. Prefer specific instructions over general ones
