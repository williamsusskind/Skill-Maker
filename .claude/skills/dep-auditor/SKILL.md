---
name: dep-auditor
description: Audits project dependencies for outdated versions, known security vulnerabilities, unused packages, and license compatibility issues. Supports npm, pip, cargo, and go modules. Use when user says "audit dependencies", "check for vulnerabilities", "review packages", "dependency check", or "security audit".
context: fork
agent: general-purpose
argument-hint: "[package-manager or directory]"
---

# Dependency Auditor

Audit project dependencies for security, freshness, usage, and license issues.

## Step 1: Detect Package Manager

If $ARGUMENTS specifies a package manager (npm, pip, cargo, go) or directory, use that. Otherwise, scan the project root for dependency manifest files to determine the ecosystem:

| File Found | Ecosystem |
|-----------|-----------|
| `package.json` + (`package-lock.json` or `yarn.lock` or `pnpm-lock.yaml`) | npm / yarn / pnpm |
| `requirements.txt` or `pyproject.toml` or `Pipfile` or `poetry.lock` | pip / poetry / pipenv |
| `Cargo.toml` + `Cargo.lock` | cargo |
| `go.mod` + `go.sum` | Go modules |

Read the primary dependency file to extract the full list of direct dependencies and their declared version ranges. Note the count of direct dependencies and, if a lock file exists, the count of transitive dependencies.

If multiple ecosystems are detected (e.g., a project with both `package.json` and `requirements.txt`), audit each one separately.

## Step 2: Check for Vulnerabilities

Run the appropriate audit command for the detected ecosystem:

- **npm:** `npm audit --json`
- **yarn (v1):** `yarn audit --json`
- **yarn (berry):** `yarn npm audit --json`
- **pnpm:** `pnpm audit --json`
- **pip:** `pip-audit --format=json` (if installed) or `safety check --json` (if installed)
- **cargo:** `cargo audit --json` (if cargo-audit is installed)
- **Go:** `govulncheck ./...` (if installed)

If the audit tool is not installed or not available:
1. Note which tool is missing.
2. Suggest installation: e.g., `cargo install cargo-audit`, `pip install pip-audit`.
3. List packages that should be checked manually against the GitHub Advisory Database.

For each vulnerability found, record:
- Package name and installed version
- CVE ID (if available)
- Severity (Critical / High / Medium / Low)
- Fixed version (if available)
- Brief description of the vulnerability

## Step 3: Check for Outdated Dependencies

Run the appropriate outdated command:

- **npm:** `npm outdated --json`
- **pip:** `pip list --outdated --format=json`
- **cargo:** `cargo outdated` (if cargo-outdated is installed)
- **Go:** `go list -u -m all`

Categorize each outdated dependency:

| Update Type | Risk Level | Action |
|------------|------------|--------|
| Patch (1.2.3 -> 1.2.4) | Low | Generally safe to apply |
| Minor (1.2.3 -> 1.3.0) | Medium | Review changelog before updating |
| Major (1.2.3 -> 2.0.0) | High | Breaking changes likely; read migration guide |

## Step 4: Detect Unused Dependencies

Check whether each direct dependency is actually imported in the source code:

1. Get the list of direct dependencies from the manifest file.
2. For each dependency, use Grep to search `src/` (and other source directories) for import or require statements matching the package name.
3. Account for edge cases:
   - **devDependencies** used only in scripts, configs, or build tools are NOT unused.
   - **Peer dependencies** may be used transitively by other packages.
   - **CLI tools** in devDependencies (check `scripts` in `package.json`, not imports).
   - **Type packages** (`@types/*`): check if the corresponding runtime package exists.
   - **Plugins** (babel plugins, eslint plugins, webpack loaders): check config files, not imports.
   - **PostCSS/Tailwind plugins**: check CSS config files.

Flag as potentially unused only if no matching import or config reference is found.

## Step 5: License Check

Consult `references/audit-checklist.md` for license compatibility rules.

1. Determine the project's own license from `LICENSE` file or the `license` field in the manifest.
2. For each dependency, find its license:
   - npm: `license` field in `node_modules/PACKAGE/package.json` or run `npm ls --json`
   - pip: package metadata
   - cargo: `Cargo.toml` of dependency
   - Go: license file in module cache
3. Flag issues:
   - **Copyleft in permissive project:** GPL or AGPL dependency in an MIT/Apache project.
   - **Unknown license:** No license field or unrecognized license string.
   - **Missing license:** No LICENSE file in the dependency.
   - **License conflicts:** Incompatible license combinations per the compatibility matrix.

## Step 6: Generate Report

Output a structured report organized by severity:

```
=== Dependency Audit Report ===
Project: (project name)
Ecosystem: (detected ecosystem)
Total dependencies: X direct, Y transitive

--- CRITICAL ---
(Vulnerabilities with CVSS 9.0+, actively exploited)
- package@version: CVE-XXXX-XXXXX (severity)
  Fix: upgrade to version X.Y.Z

--- WARNING ---
(High severity vulns, outdated major versions, license concerns)
- package@version: N major versions behind (current -> latest)
- package@version: GPL-3.0 license in MIT project

--- INFO ---
(Minor/patch updates, unused dependencies, suggestions)
- package@version: patch update available (current -> latest)
- package: appears unused (no imports found)

--- SUMMARY ---
Vulnerabilities: X critical, Y high, Z medium, W low
Outdated: X major, Y minor, Z patch
Potentially unused: X packages
License issues: X conflicts, Y unknown

--- RECOMMENDED ACTIONS ---
1. (Highest priority action)
2. (Next priority action)
...
```

Prioritize recommended actions by:
1. Critical vulnerabilities with known exploits
2. High severity vulnerabilities
3. License compliance issues
4. Major version updates for core dependencies
5. Removing unused dependencies
6. Minor and patch updates
