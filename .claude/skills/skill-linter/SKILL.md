---
name: skill-linter
description: Validates Claude Code skills against all format rules. Checks SKILL.md structure, frontmatter fields, naming conventions, file organization, and context optimization. Reports issues with severity and fix suggestions. Use when user says "lint my skills", "validate skill", "check skill format", or "audit skills".
context: fork
agent: general-purpose
argument-hint: "[skill-name or path]"
---

# Skill Linter

Validate Claude Code skills against all formatting and structural rules.

## Step 1: Find Skills to Lint

Determine which skills to validate:

- **If `$ARGUMENTS` is a skill name:** Look for it in `.claude/skills/$ARGUMENTS/`.
- **If `$ARGUMENTS` is a path:** Use that path directly.
- **If no argument:** Scan both locations for all skills:
  - `.claude/skills/` (project skills)
  - `~/.claude/skills/` (personal skills)

Use Glob to find all `SKILL.md` files: `.claude/skills/*/SKILL.md` and `~/.claude/skills/*/SKILL.md`.

List all found skill directories. If none found, report that and stop.

## Step 2: Load the Checklist

Read the create-skill checklist for the full set of rules. If the file exists at `.claude/skills/create-skill/references/checklist.md`, read it and use it as the authoritative rule set. Otherwise, use the built-in checks below.

## Step 3: Validate Each Skill

For each skill found, run every check below. Track results as PASS, WARN, or FAIL for each check.

### Structure Checks

1. **Folder name is kebab-case** (FAIL if not). Check: only lowercase letters, numbers, and hyphens. No underscores, no uppercase, no spaces.
2. **SKILL.md exists with exact casing** (FAIL if not). The file must be exactly `SKILL.md`, not `skill.md`, `Skill.md`, or any other variation.
3. **No README.md in the skill folder** (FAIL if present). Skills must not contain a README.md file.
4. **Supporting files in proper subdirectories** (WARN if loose files). Check that non-SKILL.md files are in `references/`, `scripts/`, or `templates/` subdirectories.

### Frontmatter Checks

Read the SKILL.md file and parse the YAML frontmatter (content between the first `---` and second `---`).

5. **Frontmatter exists** (FAIL if missing). File must start with `---` on line 1.
6. **Frontmatter closes** (FAIL if unclosed). A second `---` must exist after the opening one.
7. **`name` field exists** (FAIL if missing).
8. **`name` is kebab-case** (FAIL if not). Same rules as folder name.
9. **`name` matches folder name** (FAIL if mismatch). The `name` field must exactly match the directory name containing the SKILL.md.
10. **`name` is max 64 characters** (FAIL if longer).
11. **`name` does not contain "claude" or "anthropic"** (FAIL if it does). Case-insensitive check.
12. **`description` field exists** (FAIL if missing).
13. **`description` is under 1024 characters** (FAIL if longer).
14. **`description` includes WHAT it does** (WARN if unclear). Check that the description contains a verb phrase describing the action.
15. **`description` includes WHEN to use it** (WARN if missing). Check for trigger phrases like "Use when", "Use this when", or similar.
16. **No XML angle brackets in frontmatter** (FAIL if found). Check all frontmatter values for `<` or `>` characters.
17. **Valid YAML syntax** (FAIL if malformed). The frontmatter must parse as valid YAML.

### Instruction Checks

Analyze the body content (everything after the closing `---` of frontmatter).

18. **Instructions are present** (FAIL if body is empty or trivially short).
19. **Sequential workflows use numbered steps** (WARN if a multi-step process uses bullets instead of numbers).
20. **Commands use actual syntax** (WARN if commands are pseudocode like "run the build command" instead of actual commands like `npm run build`).
21. **Referenced files exist** (FAIL for each missing reference). Use Grep to find references to files in `references/`, `scripts/`, or `templates/` and verify each file exists with Glob.
22. **Total SKILL.md line count is under 500** (WARN if over). Count lines in the file.

### Context Efficiency Checks

23. **`context: fork` used for read-heavy skills** (WARN if a skill does heavy reading/research without fork). Check if the skill instructs reading many files but does not use `context: fork`.
24. **`$ARGUMENTS` used where appropriate** (WARN if skill expects input but does not reference `$ARGUMENTS`).
25. **Detailed docs in references/ not inlined** (WARN if SKILL.md exceeds 300 lines and has no references/ directory).
26. **Tool restrictions applied where appropriate** (INFO). Note if the skill could benefit from `allowed-tools` or `disallowed-tools`.

## Step 4: Report Results

For each skill, output a report:

```
== skill-name ==
Status: PASS | WARN | FAIL

Issues:
  [FAIL] #9 name "my_skill" does not match folder "my-skill" (line 2)
         Fix: Change name field to "my-skill"
  [WARN] #22 SKILL.md is 523 lines (over 500 limit)
         Fix: Move detailed reference content to references/ files
  [PASS] All other checks passed (24/26)
```

At the end, print a summary:

```
=== Summary ===
Skills checked: X
Passed: Y (all checks passed)
Warnings: Z (passed with warnings)
Failed: W (has FAIL-level issues)
```

## Severity Guide

- **FAIL:** Must fix. The skill will not work correctly or violates a hard rule.
- **WARN:** Should fix. The skill works but does not follow best practices.
- **INFO:** Optional improvement suggestion.
