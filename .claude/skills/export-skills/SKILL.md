---
name: export-skills
description: Exports selected skills from this collection into another project's .claude/skills/ directory. Use when user says "export skills", "copy skills to project", "add skills to project", "provision skills", or "install skills".
disable-model-invocation: true
argument-hint: skill-names [--target /path/to/project]
---

# Export Skills

Copy selected skills from this Skill Maker collection into another project.

## Input

Parse `$ARGUMENTS` for:
- **Skill names**: One or more kebab-case skill names (positional, space-separated)
- **--target flag**: Optional path to the destination project root. If omitted, ask the user with AskUserQuestion.

Example invocations:
- `/export-skills code-reviewer test-generator --target /path/to/project`
- `/export-skills build-agent debug-investigator`
- `/export-skills --target ~/my-app code-reviewer`

## Workflow

### Step 1: Parse Arguments

Extract skill names and target path from `$ARGUMENTS`.

If no skill names are provided, list all available skills and ask the user to pick:

```
Available skills:
  api-scaffold, batch-processor, build-agent, build-subagent,
  code-reviewer, context-preserver, create-skill, debug-investigator,
  dep-auditor, doc-generator, eval-builder, git-workflow,
  mcp-server-builder, md-optimizer, migration-planner, perf-optimizer,
  project-organizer, prompt-engineer, refactor-planner, skill-linter,
  test-generator, tool-builder, ui-builder, ui-ux-auditor
```

If no `--target` path, ask the user with AskUserQuestion: "Which project should I export these skills to? Provide the absolute path to the project root."

### Step 2: Validate

For each requested skill name:
1. Check it exists in this project's `.claude/skills/<name>/SKILL.md`
2. If not found, report the error and skip it (continue with valid ones)

Validate the target path:
1. Confirm the directory exists
2. If it doesn't exist, report the error and stop

### Step 3: Copy Skills

For each valid skill:
1. Check if `.claude/skills/<name>/` already exists at the target
2. If it exists, warn the user and ask whether to overwrite or skip (use AskUserQuestion)
3. Create `<target>/.claude/skills/` if it doesn't exist yet
4. Copy the entire skill directory (SKILL.md + references/) using:
   ```
   cp -r "<source>/.claude/skills/<name>" "<target>/.claude/skills/<name>"
   ```

### Step 4: Report

Print a summary:

```
Exported to: /path/to/project/.claude/skills/

  Copied:
    code-reviewer  (SKILL.md + 1 reference)
    test-generator (SKILL.md + 1 reference)

  Skipped:
    debug-investigator (already exists, user chose to skip)

  Errors:
    foo-bar (not found in collection)
```
