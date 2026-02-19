# Systematic Debugging Methodology

## The Scientific Method for Debugging

1. **Observe:** Collect all symptoms (error message, stack trace, logs, timing)
2. **Hypothesize:** Form a theory about the root cause
3. **Predict:** If the hypothesis is correct, what else should be true?
4. **Test:** Verify the prediction
5. **Repeat:** If prediction fails, revise hypothesis

## Binary Search Debugging

- Comment out half the suspicious code
- Does the bug persist? Then it is in the other half
- Repeat until you find the minimal reproducing code
- Works for: mysterious failures, performance issues, memory leaks

## Rubber Duck Debugging

- Explain the code line-by-line to understand flow
- Often reveals assumptions that do not hold
- Works for: logic errors, "this should work" bugs

## Common Root Cause Patterns

### State Corruption
- Shared mutable state modified by multiple callers
- Closure capturing variable by reference
- Cache serving stale data
- **Fix:** Immutability, proper scoping, cache invalidation

### Timing Issues
- Async operation completes in unexpected order
- Race condition between concurrent operations
- Timeout too short for slow operations
- **Fix:** Proper await/sync, locks, retry with backoff

### Integration Mismatches
- API response shape changed
- Database schema does not match ORM model
- Library version incompatibility
- **Fix:** Validate at boundaries, pin versions, add contract tests

### Environment Differences
- Works locally but fails in CI/production
- Missing environment variable
- Different OS/runtime behavior
- **Fix:** Explicit env checks, containerization, integration tests

## Investigation Commands

- `git log --oneline -20` - Recent changes
- `git blame <file>` - Who changed what
- `git bisect` - Find the commit that introduced the bug
- `git diff HEAD~5 -- <file>` - Recent changes to specific file
- `git log --all --oneline -- <file>` - Full history of a file
