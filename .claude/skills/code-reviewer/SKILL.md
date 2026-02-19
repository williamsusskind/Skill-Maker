---
name: code-reviewer
description: Automated code review with structured feedback on logic errors, security vulnerabilities, performance issues, and best practices. Analyzes diffs or entire files. Use when user says "review this code", "code review", "review my changes", "review this PR", or "check this code".
context: fork
agent: general-purpose
argument-hint: "[file, directory, or PR number]"
---

## Review Instructions

Review the target specified by $ARGUMENTS. If $ARGUMENTS is a file or directory, review that code. If $ARGUMENTS is a PR number, review that PR. If no arguments are provided, review staged changes using `git diff --cached` or recent changes using `git diff`.

### Step 1: Gather Context
- Read the code or diff to review
- Identify the language, framework, and project patterns
- Check for related test files

### Step 2: Analyze
Run through each category from references/review-checklist.md:

**Logic:** Check for off-by-one errors, null/undefined handling, race conditions, incorrect boolean logic, missing edge cases.

**Security:** Check for injection vulnerabilities (SQL, XSS, command), hardcoded secrets, improper auth checks, insecure data handling, OWASP Top 10.

**Performance:** Check for N+1 queries, unnecessary re-renders, missing indexes, unbounded loops, memory leaks, large payload sizes.

**Readability:** Check for unclear naming, overly complex functions, missing error context, inconsistent patterns, dead code.

### Step 3: Report
For each issue found, report:
- Severity: critical / warning / suggestion
- Category: logic / security / performance / readability
- Location: file:line
- Description: what's wrong and why
- Fix: specific code suggestion

Format as a structured review. Start with a summary, then list issues by severity (critical first).

If no issues found, confirm the code looks good and note any positive patterns observed.
