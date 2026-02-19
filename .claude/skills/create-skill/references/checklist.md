# Skill Validation Checklist

## Structure
- [ ] Folder name is kebab-case (lowercase, hyphens, no spaces/underscores)
- [ ] `SKILL.md` exists with exact casing (not skill.md, SKILL.MD, etc.)
- [ ] No `README.md` inside the skill folder
- [ ] Supporting files are in subdirectories (`references/`, `scripts/`, `templates/`)

## Frontmatter
- [ ] Starts and ends with `---` delimiters
- [ ] `name` field is kebab-case, matches folder name
- [ ] `name` is max 64 characters
- [ ] `name` does not contain "claude" or "anthropic"
- [ ] `description` is present and under 1024 characters
- [ ] `description` includes WHAT the skill does
- [ ] `description` includes WHEN to use it (trigger phrases)
- [ ] No XML angle brackets (`<` or `>`) anywhere in frontmatter
- [ ] Optional fields only added when actually needed

## Instructions
- [ ] Instructions are specific and actionable (not vague)
- [ ] Steps are numbered for sequential workflows
- [ ] Commands include actual syntax, not placeholders
- [ ] Error handling included for likely failure points
- [ ] References to supporting files use relative paths
- [ ] SKILL.md is under 500 lines

## Context Efficiency
- [ ] Detailed docs moved to `references/` (not inlined)
- [ ] `context: fork` used for read-heavy or research skills
- [ ] `$ARGUMENTS` used instead of hardcoded values where appropriate
- [ ] If `argument-hint` is in frontmatter, `$ARGUMENTS` is referenced in the body
- [ ] If `$ARGUMENTS` is referenced in the body, `argument-hint` is in frontmatter
- [ ] `!`command`` used for dynamic data injection where helpful
- [ ] Tool restrictions applied via `allowed-tools` where appropriate

## Triggering
- [ ] 3+ trigger phrases that SHOULD activate the skill
- [ ] 2+ phrases that should NOT activate it
- [ ] `disable-model-invocation: true` set for side-effect workflows
- [ ] `user-invocable: false` set for background knowledge skills

## Common Mistakes to Avoid
- Description too vague ("Helps with projects")
- Description missing trigger phrases
- Frontmatter missing `---` delimiters
- Skill name with spaces or capitals
- Verbose SKILL.md that should use references/
- Missing `disable-model-invocation` on destructive operations
- Using `context: fork` on convention skills (they need inline context)
- Having `argument-hint` without `$ARGUMENTS` in body (or vice versa)
