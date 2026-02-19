# Skill Patterns Reference

## Pattern Selection Guide

| Your need                            | Pattern                        | Key feature                    |
|--------------------------------------|--------------------------------|--------------------------------|
| Multi-step process in order          | Sequential Workflow            | Step dependencies, validation  |
| Workflows spanning multiple services | Multi-MCP Coordination         | Phase separation, data passing |
| Output quality improves with loops   | Iterative Refinement           | Quality gates, validation      |
| Same goal, different tools by context| Context-Aware Selection        | Decision trees, fallbacks      |
| Specialized domain knowledge         | Domain Intelligence            | Embedded expertise, compliance |
| Reference info for ongoing work      | Convention/Knowledge Base      | Inline context, no side effects|
| Research without polluting context   | Isolated Research              | `context: fork`, subagent      |

---

## Pattern 1: Sequential Workflow

**Use when:** Steps must execute in order with dependencies.

```yaml
---
name: onboard-customer
description: End-to-end customer onboarding. Use when user says "onboard", "new customer", or "create account".
disable-model-invocation: true
argument-hint: [customer-name]
---

## Onboard Customer: $ARGUMENTS

### Step 1: Create Account
Create customer record. Confirm name, email, company.

### Step 2: Setup Payment
WAIT for payment verification before proceeding.

### Step 3: Create Subscription
Link subscription to account from Step 1.

### Step 4: Send Welcome
Confirm all steps completed. Send summary to user.
```

**Key techniques:** Explicit ordering, validation gates, rollback instructions.

---

## Pattern 2: Convention/Knowledge Base

**Use when:** Claude needs background knowledge applied to current work.

```yaml
---
name: api-standards
description: REST API conventions for this project. Loaded when writing endpoints, routes, or API handlers.
user-invocable: false
---

## API Standards
- URL paths: kebab-case (`/user-profiles`)
- JSON properties: camelCase (`firstName`)
- Pagination: cursor-based, `?cursor=X&limit=N`
- Errors: `{ error: { code, message, details } }`
- Auth: Bearer token in Authorization header
- Versions: URL path (`/v1/`, `/v2/`)
```

**Key techniques:** `user-invocable: false`, concise rules, no side effects.

---

## Pattern 3: Isolated Research

**Use when:** Skill reads many files; don't pollute main context.

```yaml
---
name: investigate
description: Deep codebase investigation. Use when asked to research, investigate, or understand how something works in the codebase.
context: fork
agent: Explore
---

Research $ARGUMENTS:

1. Find relevant files with Glob and Grep
2. Read and analyze code paths
3. Check git history: `git log --oneline -20 -- <relevant-files>`
4. Return summary with specific file:line references
```

**Key techniques:** `context: fork`, `agent: Explore`, summary-only return.

---

## Pattern 4: Task with Side Effects

**Use when:** Skill performs actions (deploy, commit, send messages).

```yaml
---
name: deploy
description: Deploy application to production
disable-model-invocation: true
allowed-tools: Bash(npm *), Bash(git *), Bash(gh *)
---

Deploy to production:

1. Run test suite: `npm test`
   - STOP if any tests fail
2. Build: `npm run build`
3. Tag release: `git tag v$0`
4. Push: `git push origin main --tags`
5. Create release: `gh release create v$0`
6. Report deployment status to user
```

**Key techniques:** `disable-model-invocation: true`, tool restrictions, stop conditions.

---

## Pattern 5: Dynamic Context Injection

**Use when:** Skill needs live data before Claude processes it.

```yaml
---
name: review-pr
description: Review current pull request
context: fork
agent: general-purpose
---

## PR Context
- Diff: !`gh pr diff`
- Description: !`gh pr view`
- Changed files: !`gh pr diff --name-only`

## Review Instructions
1. Check for bugs, security issues, performance problems
2. Verify error handling
3. Flag missing tests
4. Provide specific file:line feedback
```

**Key techniques:** `!`command`` preprocessing, `context: fork` for isolation.

---

## Pattern 6: Iterative Refinement

**Use when:** Quality improves with multiple passes.

```yaml
---
name: generate-docs
description: Generate documentation for a module. Use when asked to document code, write API docs, or create technical docs.
argument-hint: [file-or-directory]
---

## Generate Docs for $ARGUMENTS

### Pass 1: Draft
- Read all files in scope
- Generate initial documentation

### Pass 2: Validate
- Check all public functions are documented
- Verify code examples compile/run
- Confirm cross-references are valid

### Pass 3: Polish
- Fix issues from Pass 2
- Ensure consistent formatting
- Add table of contents if >3 sections

### Output
Write to `docs/` directory alongside source files.
```

---

## Context Optimization Strategies

### Keep main context clean
- Use `context: fork` for read-heavy skills
- Delegate research to subagents
- Return summaries, not raw data

### Minimize skill footprint
- SKILL.md under 500 lines
- Move reference material to `references/`
- Link, don't inline: `See references/api-guide.md`

### Use dynamic injection
- `!`command`` for live data (git status, PR info, env vars)
- `$ARGUMENTS` for user input
- Avoid hardcoding values that change

### Choose the right execution model
- **Inline** (default): Skill runs in main context. Best for conventions, quick tasks.
- **Forked** (`context: fork`): Isolated context. Best for research, heavy reads, analysis.
- **With specific agent**: `agent: Explore` for read-only, `agent: general-purpose` for full access.
