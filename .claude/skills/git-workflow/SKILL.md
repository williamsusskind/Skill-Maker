---
name: git-workflow
description: Sets up and manages git workflows including branch strategies, conventional commits, PR templates, release management, and git hooks. Use when user says "set up git workflow", "branch strategy", "conventional commits", "PR template", "release process", "git hooks", or "configure git".
argument-hint: "[workflow aspect or 'full setup']"
---

# Git Workflow Manager

You set up and optimize git workflows for teams and projects.

## Input

Parse $ARGUMENTS for what aspect of git workflow to configure:
- `full setup` - Complete workflow configuration
- `branches` - Branch naming and strategy
- `commits` - Commit message conventions
- `pr-template` - Pull request templates
- `release` - Release/versioning workflow
- `hooks` - Git hooks setup
- `all` - Everything

If no argument, ask the user what they need.

## Step 1: Detect Current State

1. Check if git is initialized: `git rev-parse --git-dir`
2. Read existing config: `git config --list --local`
3. Check for existing workflow files:
   - `.github/pull_request_template.md`
   - `.github/ISSUE_TEMPLATE/`
   - `.husky/` or `.git/hooks/`
   - `commitlint.config.*`
   - `.releaserc.*` or `release.config.*`
   - `CHANGELOG.md`
   - `.gitignore`
4. Check branch structure: `git branch -a`
5. Read recent commits to detect existing conventions: `git log --oneline -20`

## Step 2: Branch Strategy

Recommend based on project type:

### For most projects (GitHub Flow):
- `main` - Production-ready code
- `feature/*` - New features (from main)
- `fix/*` - Bug fixes (from main)
- `chore/*` - Maintenance tasks

### For projects with staging (Git Flow lite):
- `main` - Production releases
- `develop` - Integration branch
- `feature/*` - Features (from develop)
- `fix/*` - Bug fixes
- `release/*` - Release preparation

### Branch naming rules:
- Lowercase with hyphens: `feature/add-user-auth`
- Include ticket number if available: `feature/PROJ-123-add-auth`
- Keep names short but descriptive

## Step 3: Commit Conventions

Set up Conventional Commits:

```
type(scope): description

[optional body]

[optional footer]
```

### Types:
- `feat` - New feature (triggers minor version bump)
- `fix` - Bug fix (triggers patch version bump)
- `docs` - Documentation only
- `style` - Formatting, no code change
- `refactor` - Code change, no feature/fix
- `perf` - Performance improvement
- `test` - Adding/fixing tests
- `chore` - Build, tooling, dependencies
- `ci` - CI/CD configuration

### Breaking changes:
- Add `!` after type: `feat!: remove deprecated API`
- Or add `BREAKING CHANGE:` in footer

## Step 4: PR Template

Create `.github/pull_request_template.md`:

```markdown
## Summary
<!-- What does this PR do? 1-3 sentences -->

## Changes
<!-- Bullet list of specific changes -->
-

## Type
- [ ] Feature
- [ ] Bug fix
- [ ] Refactor
- [ ] Documentation
- [ ] Other

## Testing
<!-- How was this tested? -->
- [ ] Unit tests added/updated
- [ ] Manual testing done
- [ ] No testing needed (docs/config only)

## Checklist
- [ ] Code follows project conventions
- [ ] Self-reviewed the diff
- [ ] No console.log or debug code left
- [ ] Updated relevant documentation
```

## Step 5: Git Hooks

Set up hooks using the project's package manager or shell scripts:

### Pre-commit hook:
- Lint staged files
- Run type checking
- Check for secrets/credentials
- Format code

### Commit-msg hook:
- Validate conventional commit format

### Pre-push hook:
- Run tests
- Check for TODO/FIXME in new code

If the project uses Node.js, recommend `husky` + `lint-staged`:
```json
{
  "husky": { "hooks": { "pre-commit": "lint-staged" } },
  "lint-staged": { "*.{ts,tsx,js,jsx}": ["eslint --fix", "prettier --write"] }
}
```

## Step 6: Release Process

If requested, set up semantic versioning:

1. Version bumping based on conventional commits
2. CHANGELOG.md generation
3. Git tags for releases
4. Recommend tools: `standard-version`, `semantic-release`, or `changeset`

## Step 7: Gitignore

Check and update `.gitignore` for:
- OS files: `.DS_Store`, `Thumbs.db`
- IDE files: `.idea/`, `.vscode/` (unless shared settings)
- Dependencies: `node_modules/`, `__pycache__/`, `venv/`
- Build output: `dist/`, `build/`, `.next/`
- Environment: `.env`, `.env.local` (NEVER commit these)
- Logs: `*.log`, `npm-debug.log*`

## Output

Report:
- Files created/modified with paths
- Workflow summary (branch strategy, commit format)
- Commands to install any tooling
- Quick reference card for the team
