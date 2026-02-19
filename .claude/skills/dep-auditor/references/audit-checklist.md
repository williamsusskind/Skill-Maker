# Dependency Audit Checklist

## Vulnerability Assessment

### Severity Levels (CVSS v3)

| Severity | CVSS Score | Action Required |
|----------|-----------|-----------------|
| Critical | 9.0 - 10.0 | Immediate fix; block deployment until resolved |
| High | 7.0 - 8.9 | Fix within days; prioritize in current sprint |
| Medium | 4.0 - 6.9 | Fix within weeks; schedule in upcoming sprint |
| Low | 0.1 - 3.9 | Fix when convenient; include in next maintenance cycle |

### For Each Vulnerability Record

- CVE ID (e.g., CVE-2024-12345)
- Affected package name and installed version
- Affected version range
- Fixed version (if available)
- Description of the vulnerability
- Whether it is exploitable in the project's context (network-accessible, user input reaches it, etc.)
- CVSS score and vector string

### Prioritization

Prioritize based on exploitability in context, not just CVSS score:
1. Vulnerabilities in packages that process user input directly
2. Vulnerabilities in network-facing dependencies
3. Vulnerabilities in build/dev tools (lower risk, only affects developers)
4. Theoretical vulnerabilities in unused code paths

---

## License Compatibility Matrix

### Common Open Source Licenses

| License | Type | Key Restriction |
|---------|------|----------------|
| MIT | Permissive | Attribution only |
| BSD-2-Clause | Permissive | Attribution only |
| BSD-3-Clause | Permissive | Attribution, no endorsement |
| Apache-2.0 | Permissive | Attribution, patent grant |
| ISC | Permissive | Attribution only |
| Unlicense | Public Domain | None |
| GPL-2.0 | Copyleft | Derivative works must be GPL |
| GPL-3.0 | Copyleft | Derivative works must be GPL |
| LGPL-2.1 | Weak Copyleft | Dynamic linking OK, modifications must be LGPL |
| LGPL-3.0 | Weak Copyleft | Dynamic linking OK, modifications must be LGPL |
| AGPL-3.0 | Network Copyleft | Network use triggers copyleft |
| MPL-2.0 | File-level Copyleft | Modified files must be MPL, new files can be any |

### Compatibility When Your Project Is:

**MIT Licensed:**
| Dependency License | Compatible? | Notes |
|-------------------|-------------|-------|
| MIT, BSD, ISC, Unlicense | Yes | No restrictions |
| Apache-2.0 | Yes | Include NOTICE file if present |
| MPL-2.0 | Yes | MPL files stay MPL, your files stay MIT |
| LGPL-2.1/3.0 | Conditional | OK if dynamically linked; static linking may trigger copyleft |
| GPL-2.0/3.0 | No (if distributing) | Your entire project would need to be GPL |
| AGPL-3.0 | No (if distributing) | Same as GPL, plus network use triggers it |

**Apache-2.0 Licensed:**
| Dependency License | Compatible? | Notes |
|-------------------|-------------|-------|
| MIT, BSD, ISC, Unlicense | Yes | No restrictions |
| Apache-2.0 | Yes | Combine NOTICE files |
| MPL-2.0 | Yes | MPL files stay MPL |
| LGPL-2.1/3.0 | Conditional | Same as MIT above |
| GPL-2.0 | No | GPL-2.0 is not compatible with Apache-2.0 |
| GPL-3.0 | No (if distributing) | Entire project must be GPL-3.0 |
| AGPL-3.0 | No (if distributing) | Same as GPL-3.0 |

**GPL-3.0 Licensed:**
| Dependency License | Compatible? | Notes |
|-------------------|-------------|-------|
| MIT, BSD, ISC, Apache-2.0 | Yes | All permissive licenses are GPL-compatible |
| GPL-3.0, LGPL-3.0 | Yes | Same license family |
| GPL-2.0 | Conditional | Only if "or later" clause present |
| AGPL-3.0 | No (for non-network) | AGPL adds network copyleft obligation |

**Proprietary / Closed Source:**
| Dependency License | Compatible? | Notes |
|-------------------|-------------|-------|
| MIT, BSD, ISC, Unlicense | Yes | Include attribution as required |
| Apache-2.0 | Yes | Include NOTICE, respect patent terms |
| MPL-2.0 | Conditional | Modified MPL files must be disclosed |
| LGPL | Conditional | Must allow relinking (dynamic linking preferred) |
| GPL, AGPL | No | Cannot use in proprietary software |

---

## Deprecation and Maintenance Signals

### Red Flags (package may be abandoned)

- Package explicitly marked as deprecated in the registry
- No commits to the repository in 2+ years
- No releases in 2+ years despite open issues
- Open security issues with no response
- Repository archived on GitHub
- README states "use X instead" or "this project is no longer maintained"
- Maintainer has publicly announced abandonment
- Transfer of ownership to an unknown party

### Yellow Flags (may need attention)

- Single maintainer with low activity
- No CI/CD pipeline visible
- Test coverage appears low or tests are failing
- Many open issues with no triage
- Last release was a long time ago but project may be "complete"

---

## Unused Dependency Detection Heuristics

### What Counts as "Used"

- Direct import/require in source code (`import X from 'package'` or `require('package')`)
- Referenced in configuration files (babel plugins, eslint configs, webpack loaders, etc.)
- Used in build scripts (`package.json` scripts section)
- Peer dependency required by another installed package
- Type package (`@types/X`) where `X` is installed
- PostCSS/Tailwind plugins referenced in CSS configs
- CLI tools invoked in scripts or CI/CD pipelines

### What Counts as "Unused"

- No import/require matching the package name or its known entry points
- Not referenced in any configuration file
- Not invoked in any script
- Not a peer dependency of any installed package

### Edge Cases to Handle Carefully

- Packages with names different from their import path (e.g., `@scope/package` imported as `@scope/package/subpath`)
- Packages that register side effects on import (CSS frameworks, polyfills)
- Packages used only in development scripts that are not in the source tree
- Monorepo internal packages
- Dynamic imports using variables (`import(variableName)`)

---

## Update Strategy

### Patch Updates (x.y.Z)

- Generally safe to apply immediately
- Should only contain bug fixes
- Run tests after updating
- Can be automated with Dependabot/Renovate

### Minor Updates (x.Y.0)

- Review the changelog before updating
- May add new features, should not break existing API
- Run full test suite after updating
- Review for any deprecation notices

### Major Updates (X.0.0)

- Read the migration guide before updating
- Expect breaking changes in API, behavior, or requirements
- Plan dedicated time for the update
- Update one major dependency at a time
- Run full test suite and manual testing

### Lock File Best Practices

- Always commit lock files (`package-lock.json`, `yarn.lock`, `Cargo.lock`, etc.)
- Update lock files intentionally, not accidentally
- Use exact versions in lock files, ranges in manifests
- Review lock file changes in pull requests

### Automation Recommendations

- Use Dependabot or Renovate for automated update PRs
- Configure auto-merge for patch updates with passing CI
- Group related updates (e.g., all `@types/*` packages)
- Set update schedule (weekly for patches, monthly for minors)
- Require CI to pass before merging any dependency update
