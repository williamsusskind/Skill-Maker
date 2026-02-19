---
name: refactor-planner
description: Analyzes code for refactoring opportunities including code smells, complexity hotspots, duplication, and tight coupling. Produces a prioritized refactoring plan with specific transformations. Use when user says "plan a refactor", "analyze for refactoring", "find code smells", "technical debt", or "simplify this code".
context: fork
agent: Explore
allowed-tools: Read, Grep, Glob, Bash(git log *)
argument-hint: "[files, directory, or scope]"
---

## Analyze for Refactoring

### Step 1: Scope
If $ARGUMENTS specifies files or directories, focus there. Otherwise, scan the project for hotspots.

### Step 2: Detect Code Smells
Consult references/refactor-catalog.md and check for:

**Complexity smells:**
- Functions longer than 30 lines
- Cyclomatic complexity over 10
- Deep nesting (more than 3 levels)
- Long parameter lists (more than 4 params)

**Duplication smells:**
- Copy-pasted code blocks
- Similar logic in multiple places
- Repeated patterns that could be abstracted

**Coupling smells:**
- Circular dependencies between modules
- God objects/classes that do too much
- Feature envy (methods using other class's data extensively)
- Shotgun surgery (one change requires editing many files)

**Design smells:**
- Dead code (unreachable, unused exports)
- Speculative generality (unused abstractions)
- Inconsistent patterns within the codebase
- Missing abstraction boundaries

### Step 3: Prioritize
Rank findings by:
1. **Impact:** How much does this hurt maintainability/readability
2. **Risk:** How likely is this to cause bugs
3. **Effort:** How hard is the refactoring
4. **Dependencies:** What must change first

### Step 4: Plan
For each refactoring:
- Specific transformation (Extract Method, Move Function, etc.)
- Which files and line ranges are affected
- Suggested approach
- Risk level and testing strategy

### Step 5: Report
Output a prioritized refactoring plan:
- Summary of findings
- Quick wins (low effort, high impact) first
- Medium-term improvements
- Long-term architectural changes
- Estimated scope per item
