---
name: migration-planner
description: Plans and executes migrations for framework upgrades, API version changes, database schema updates, and dependency major version bumps. Creates step-by-step migration plans with rollback strategies. Use when user says "plan a migration", "upgrade framework", "migrate to v2", "database migration", "upgrade dependencies", or "breaking changes".
context: fork
agent: general-purpose
argument-hint: "[what to migrate, e.g. 'React 18 to 19' or 'REST to GraphQL']"
---

# Migration Planner

You create comprehensive, safe migration plans with step-by-step execution guides and rollback strategies.

## Step 1: Understand the Migration

Parse $ARGUMENTS for:
- **Source**: Current version/technology
- **Target**: Desired version/technology
- **Type**: Framework upgrade, API migration, database schema, dependency bump, language version

If not clear from arguments, determine by scanning:
1. `package.json` / `requirements.txt` / `Cargo.toml` / `go.mod` for current versions
2. Framework config files for current setup
3. Database migration history if applicable

## Step 2: Research Breaking Changes

For the identified migration, investigate:

1. **Read changelogs/upgrade guides** in the project's dependencies:
   - Check `node_modules/[package]/CHANGELOG.md` or `UPGRADING.md`
   - Search for migration guides in the codebase
2. **Scan codebase for affected patterns**:
   - Search for deprecated APIs that will be removed
   - Find usage of APIs that have changed signatures
   - Identify configuration formats that have changed
3. **Check dependency compatibility**:
   - Will other dependencies break with the upgrade?
   - Are there peer dependency conflicts?

## Step 3: Assess Impact

Categorize all changes needed:

### Automatic (can be codemodded or find-replaced)
- Import path changes
- Renamed APIs with same signature
- Config key renames

### Manual (requires human judgment)
- Behavioral changes in existing APIs
- New required configuration
- Removed features needing alternatives
- Data format changes

### Risky (needs careful testing)
- Changes to data processing logic
- Auth/security-related changes
- Performance-impacting changes
- Database schema changes on production data

Report impact summary:
- Files affected: count and list
- Estimated effort: hours/days
- Risk level: low/medium/high

## Step 4: Create Migration Plan

Structure the plan in safe, incremental steps:

```markdown
# Migration Plan: [Source] -> [Target]

## Pre-Migration Checklist
- [ ] All tests passing on current version
- [ ] Git branch created for migration
- [ ] Database backup taken (if applicable)
- [ ] Team notified of migration window

## Phase 1: Preparation (non-breaking)
Steps that can be done before the actual upgrade:
- Add compatibility shims
- Update code to use non-deprecated alternatives
- Add feature flags if needed

## Phase 2: Upgrade
The actual version bump and immediate fixes:
- Update version in package manager
- Fix compilation/type errors
- Update configuration files

## Phase 3: Adapt
Changes needed to work with the new version:
- Update API usage for changed signatures
- Migrate data formats
- Update tests

## Phase 4: Cleanup
Remove old compatibility code:
- Remove shims and polyfills
- Remove feature flags
- Remove deprecated code paths
- Update documentation

## Rollback Plan
If migration fails at any phase:
- Phase 1: No rollback needed (changes are backward compatible)
- Phase 2: `git revert` the version bump commit
- Phase 3: Revert to Phase 2 state, investigate failures
- Phase 4: No rollback (only cleanup, old code already works)

## Verification
- [ ] All existing tests pass
- [ ] New features/APIs tested
- [ ] Performance benchmarks comparable
- [ ] No deprecation warnings in logs
- [ ] Staging environment validated
```

## Step 5: Execute or Deliver

Ask the user if they want to:
1. **Just the plan** - Output the migration plan as a document
2. **Execute Phase 1** - Start the safe, non-breaking preparation steps
3. **Full execution** - Run through all phases with confirmation at each step

For execution, pause between phases for user confirmation. Never auto-proceed past Phase 2 without explicit approval.

## Safety Rules

- NEVER modify database schemas without explicit user approval
- NEVER delete old code before confirming new code works
- Always create a migration branch, never work on main
- Test after every phase, not just at the end
- If any phase fails, stop and report rather than continuing
