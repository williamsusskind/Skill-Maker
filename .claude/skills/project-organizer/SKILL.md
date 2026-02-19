---
name: project-organizer
description: Analyzes and reorganizes project file and folder structure following language and framework conventions. Identifies misplaced files, suggests canonical layouts, and executes reorganization. Use when user says "organize this project", "clean up folder structure", "reorganize files", "fix project layout", or "project structure".
argument-hint: "[language or framework]"
---

# Project Organizer

Reorganize project files and folders to follow language and framework conventions.

## Step 1: Analyze Current Structure

Scan the project root to understand what exists:

1. Run `ls` on the project root to see top-level files and directories.
2. Use Glob with `**/*` (limited depth) to map the full structure.
3. Identify the language and framework by checking for config files:
   - `package.json` -> Node.js / JavaScript / TypeScript
   - `tsconfig.json` -> TypeScript (confirms above)
   - `pyproject.toml` or `setup.py` or `setup.cfg` -> Python
   - `go.mod` -> Go
   - `Cargo.toml` -> Rust
   - `pom.xml` or `build.gradle` or `build.gradle.kts` -> Java / Kotlin
   - `Gemfile` -> Ruby
   - `composer.json` -> PHP
4. Read the detected config file(s) to understand:
   - Entry points and build output directories
   - Workspace/monorepo configuration
   - Any custom path aliases or mappings
5. If `$ARGUMENTS` specifies a language or framework, use that as the primary detection.

## Step 2: Compare to Conventions

Read `references/structure-conventions.md` for the detected ecosystem.

Identify deviations from convention:

- **Misplaced files:** Tests mixed with source code, configs in subdirectories instead of root, source files in root instead of `src/`.
- **Missing standard directories:** No `src/`, no `tests/`, no `docs/` where expected.
- **Naming violations:** camelCase folders in Python projects, PascalCase where kebab-case is expected, inconsistent casing.
- **Anti-patterns:** `node_modules/` committed to git, compiled output in source tree, `.env` files with secrets committed, flat root with 50+ files.
- **Gitignore gaps:** Build artifacts or dependency directories not in `.gitignore`.

## Step 3: Generate Reorganization Plan

Create a detailed plan with four sections:

1. **Directories to create** -- List each new directory and its purpose.
2. **Files to move** -- Table with columns: Current Path, New Path, Reason.
3. **Files to delete** -- Only build artifacts and generated files, never source code. List each file and why it is safe to delete.
4. **Config updates needed** -- Import paths, build config paths, tsconfig paths, package.json `main`/`exports` fields, CI/CD pipeline paths.

Note the impact:
- Count files that import/require each file being moved.
- Flag high-risk moves (files imported by 5+ other files).
- Note any git history considerations.

## Step 4: Confirm with User

Present the full plan in a clear, readable format. Specifically highlight:
- Any high-risk moves
- Files that will be deleted
- Config changes that could break the build

Ask the user: "Should I proceed with this reorganization? You can also ask me to modify the plan first."

Do NOT proceed until the user explicitly confirms.

## Step 5: Execute Reorganization

Only after user approval:

1. Create all new directories first.
2. Move files one at a time, updating imports after each move:
   - Use Grep to find all files that import/require the moved file.
   - Update each import path to the new location.
3. Update configuration files:
   - `tsconfig.json` paths and `outDir`
   - `package.json` main, exports, scripts
   - Build tool configs (webpack, vite, rollup, etc.)
   - CI/CD pipeline paths
4. Update `.gitignore` if needed.
5. Verify the project structure matches the plan.
6. Suggest the user run their build/test command to verify everything works.

## Important Notes

- Never delete source code files, only build artifacts.
- Never modify file contents beyond import path updates.
- Preserve git history by using git mv when the project is a git repo.
- If the project uses a framework with strict conventions (Next.js, Django, Rails), prioritize that framework's conventions over general language conventions.
