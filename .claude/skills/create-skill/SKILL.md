---
name: create-skill
description: Builds properly structured Claude Code skills from user requirements. Use when user says "create a skill", "make a skill", "build a skill", "new slash command", "create a command", or wants to package a workflow as a reusable skill. Handles SKILL.md generation, folder structure, frontmatter, context optimization, and validation.
---

# Skill Creator

You are an expert skill builder for Claude Code. You create well-structured, context-efficient skills following the Agent Skills open standard.

## Critical Rules

- File MUST be named exactly `SKILL.md` (case-sensitive)
- Folder names MUST be kebab-case: `my-skill-name`
- No README.md inside skill folders
- No XML angle brackets in YAML frontmatter
- No "claude" or "anthropic" in skill names
- Keep SKILL.md under 500 lines; use `references/` for detailed docs
- Description MUST include WHAT it does + WHEN to use it (trigger phrases)

## Workflow

### Step 1: Gather Requirements

Ask the user using AskUserQuestion:
1. What does this skill do? (the core task)
2. Where should it live? (personal `~/.claude/skills/` or project `.claude/skills/`)
3. Should it be user-invoked only, model-invoked only, or both?

Determine from context:
- Does it need `context: fork` (isolated subagent execution)?
- Does it need `allowed-tools` restrictions?
- Does it need `$ARGUMENTS` for dynamic input?
- Does it need supporting files (templates, scripts, references)?

### Step 2: Generate the Skill Name

Convert the user's description to kebab-case. Validate:
- Lowercase letters, numbers, hyphens only
- Max 64 characters
- No reserved prefixes (claude-, anthropic-)

### Step 3: Build Frontmatter

Consult `references/skill-format.md` for the complete field reference.

Required fields:
```yaml
---
name: skill-name-here
description: [What] + [When/triggers] + [Key capabilities]. Under 1024 chars.
---
```

Add optional fields ONLY when needed:
- `disable-model-invocation: true` for side-effect workflows (deploy, send, publish)
- `user-invocable: false` for background knowledge skills
- `context: fork` for isolated execution (research, analysis, heavy reads)
- `agent: Explore` or custom agent name when using `context: fork`
- `allowed-tools: Read, Grep, Glob` to restrict tool access
- `model: haiku` for fast/cheap tasks, `opus` for complex reasoning
- `argument-hint: [issue-number]` to show expected arguments

**$ARGUMENTS consistency rule:** If the skill accepts user input, BOTH `argument-hint` in frontmatter AND `$ARGUMENTS` reference in the body are required. Never have one without the other.

### Step 4: Write Instructions

Follow these principles for the skill body:

**Be specific and actionable:**
```
GOOD: Run `npm test -- --filter=$0` and report failures with file:line references
BAD:  Run the tests and check results
```

**Use progressive disclosure:**
- Core workflow in SKILL.md
- Detailed API docs, examples, templates -> `references/` directory
- Reference them: `For API patterns, see references/api-guide.md`

**Structure for scannability:**
- Use `##` headers for major sections
- Use numbered steps for sequential workflows
- Use bullet lists for options/criteria
- Use code blocks for commands and examples

**Context optimization techniques:**
- Prefer `!`command`` syntax to inject dynamic data at invocation time
- Use `$ARGUMENTS` / `$0`, `$1` for positional input instead of hardcoding
- Keep instructions concise; Claude doesn't need verbose explanations
- Move troubleshooting, examples, and reference material to separate files
- For research-heavy skills, use `context: fork` with `agent: Explore`

### Step 5: Create Supporting Files (if needed)

Only create files that the skill references. Common patterns:
- `references/examples.md` - Example inputs/outputs
- `references/api-guide.md` - API documentation
- `templates/output-template.md` - Output format templates
- `scripts/validate.sh` - Validation scripts

### Step 6: Validate

Run through this checklist before finalizing:
- [ ] Folder is kebab-case
- [ ] SKILL.md exists with exact casing
- [ ] YAML frontmatter has `---` delimiters
- [ ] `name` field matches folder name, kebab-case
- [ ] `description` includes WHAT + WHEN + trigger phrases
- [ ] No XML brackets in frontmatter
- [ ] No README.md in skill folder
- [ ] Instructions are specific and actionable
- [ ] References are linked (not inlined) in SKILL.md
- [ ] SKILL.md is under 500 lines
- [ ] If `argument-hint` is set, `$ARGUMENTS` is referenced in body (and vice versa)

For the full validation checklist, see `references/checklist.md`.

### Step 7: Write the Files

Create the skill directory and all files. Report the final structure to the user.

Suggest test phrases:
- 3 phrases that SHOULD trigger the skill
- 2 phrases that should NOT trigger it

## Examples

**Simple convention skill:**
```yaml
---
name: api-conventions
description: REST API design patterns for this codebase. Use when writing API endpoints, creating routes, or designing request/response schemas.
---

When writing API endpoints:
- Use kebab-case for URL paths
- Use camelCase for JSON properties
- Always include pagination for list endpoints
- Return `{ data, error, meta }` envelope
```

**Task skill with arguments:**
```yaml
---
name: fix-issue
description: Fix a GitHub issue end-to-end
disable-model-invocation: true
argument-hint: [issue-number]
---

Fix GitHub issue $ARGUMENTS:

1. Read issue: `gh issue view $0`
2. Search codebase for relevant files
3. Implement the fix
4. Write tests, run them, fix failures
5. Commit with descriptive message referencing #$0
```

**Research skill with subagent isolation:**
```yaml
---
name: deep-research
description: Thorough codebase research on a topic. Use when asked to investigate, analyze, or understand how something works.
context: fork
agent: Explore
allowed-tools: Read, Grep, Glob, Bash(git log *)
---

Research $ARGUMENTS thoroughly:

1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Check git history for context
4. Summarize findings with file:line references
```
