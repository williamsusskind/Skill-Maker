# Skill Maker

A collection of 27 Claude Code skills organized in `.claude/skills/`.

## Project Structure

- All skills live in `.claude/skills/<skill-name>/`
- Each skill has a `SKILL.md` and optional `references/` directory
- The `create-skill` meta-skill builds new skills from user requirements

## Skill-Building Rules

- File must be exactly `SKILL.md` (case-sensitive)
- Folder names: kebab-case only
- No README.md inside skill folders
- No XML brackets in YAML frontmatter
- No "claude"/"anthropic" in skill names
- Description: WHAT + WHEN + trigger phrases (max 1024 chars)
- SKILL.md under 500 lines; use `references/` for detailed docs
- `argument-hint` and `$ARGUMENTS` must always be used together (both or neither)

## Context Optimization

- `context: fork` for read-heavy/research skills
- `!`command`` for dynamic data injection
- `$ARGUMENTS` / `$0`, `$1` for positional input
- Move reference material to separate files, link from SKILL.md

## Categories

| Category | Skills |
|----------|--------|
| API & SDK Integration | api-scaffold, tool-builder, mcp-server-builder, batch-processor, prompt-engineer |
| Agent Architecture | build-agent, build-subagent, eval-builder |
| Development Workflow | code-reviewer, debug-investigator, test-generator, refactor-planner, git-workflow, migration-planner, perf-optimizer, ci-cd-builder, docker-builder |
| Project & Knowledge | project-organizer, doc-generator, skill-linter, dep-auditor, context-preserver, md-optimizer |
| UI & Design | ui-builder, ui-ux-auditor |
| Meta | create-skill, export-skills |
