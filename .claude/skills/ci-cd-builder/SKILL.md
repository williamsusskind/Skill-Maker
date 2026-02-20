---
name: ci-cd-builder
description: Generates CI/CD pipeline configurations for GitHub Actions, GitLab CI, and Bitbucket Pipelines. Detects project language and creates build, test, lint, and deploy workflows. Use when user says "set up CI/CD", "create pipeline", "add GitHub Actions", "GitLab CI", "build workflow", "deploy pipeline", or "automate tests".
disable-model-invocation: true
---

# CI/CD Builder

Generate CI/CD pipeline configurations tailored to the project.

## Step 1: Detect Project

Scan the project root for language and framework:

1. Check for config files: `package.json`, `tsconfig.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `Gemfile`, `composer.json`
2. Read the detected config to identify:
   - Package manager (npm, yarn, pnpm, pip, poetry, cargo, etc.)
   - Test command and test framework
   - Build command and output directory
   - Lint command
3. Check for existing CI configs: `.github/workflows/`, `.gitlab-ci.yml`, `bitbucket-pipelines.yml`
4. Check for monorepo indicators: workspaces in package.json, `turbo.json`, `nx.json`, `pnpm-workspace.yaml`

## Step 2: Ask User Preferences

Use AskUserQuestion to confirm:

1. **Platform**: GitHub Actions, GitLab CI, or Bitbucket Pipelines
2. **Workflows needed**: CI (test/lint on PR), CD (deploy on merge), or both
3. **Deploy target** (if CD selected): Vercel, AWS, GCP, Azure, Docker registry, or custom

## Step 3: Generate CI Workflow

Create the CI pipeline that runs on pull requests.

Include these jobs based on what the project supports:
- **Lint** - Run linter (eslint, ruff, clippy, etc.)
- **Test** - Run test suite with coverage
- **Build** - Verify the project builds successfully
- **Type check** - If TypeScript, mypy, or similar is configured

Apply best practices from `references/pipeline-patterns.md`:
- Cache dependencies (node_modules, pip cache, cargo registry)
- Use matrix builds for multiple versions where appropriate
- Set reasonable timeouts
- Use environment variables for secrets (never hardcode)
- Add concurrency groups to cancel stale runs

For GitHub Actions, write to `.github/workflows/ci.yml`.
For GitLab CI, write to `.gitlab-ci.yml` (CI stages).
For Bitbucket, write to `bitbucket-pipelines.yml` (CI section).

## Step 4: Generate CD Workflow (if requested)

Create the CD pipeline that runs on merge to main/master.

- Trigger on push to main branch only
- Include all CI checks first
- Add deployment step based on target
- Use environment protection rules where supported
- Add deployment status notifications

For GitHub Actions, write to `.github/workflows/cd.yml`.
For GitLab CI, append deploy stages to `.gitlab-ci.yml`.
For Bitbucket, append deployment section to `bitbucket-pipelines.yml`.

## Step 5: Monorepo Support

If monorepo detected:
- Add path filters so each package only triggers its own pipeline
- Use matrix strategy to run affected packages
- Cache at the workspace root level

## Step 6: Report

Print a summary of generated files and what each workflow does. Suggest the user:
1. Review the generated configs
2. Add any required secrets to their platform's settings (list which secrets are needed)
3. Push to trigger the first pipeline run

For platform-specific templates and patterns, see `references/pipeline-patterns.md`.
