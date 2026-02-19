# Comprehensive Review Checklist

Organized by category. Use this as a systematic guide during code review.

## Logic Issues
- [ ] Off-by-one errors in loops and array access
- [ ] Null/undefined/None checks before access
- [ ] Race conditions in async code
- [ ] Incorrect boolean logic (De Morgan's, short-circuit)
- [ ] Missing edge cases (empty arrays, zero values, negative numbers)
- [ ] Error handling: catch blocks that swallow errors
- [ ] Type coercion issues (== vs === in JS, implicit casts)
- [ ] Resource cleanup (file handles, connections, locks)
- [ ] Incorrect comparison operators
- [ ] Missing return statements in branches

## Security Issues
- [ ] SQL injection (raw queries with string interpolation)
- [ ] XSS (unescaped user input in HTML/templates)
- [ ] Command injection (user input in shell commands)
- [ ] Path traversal (user-controlled file paths)
- [ ] Hardcoded secrets (API keys, passwords, tokens)
- [ ] CSRF protection on state-changing endpoints
- [ ] Auth/authz: missing or incorrect permission checks
- [ ] Sensitive data in logs or error messages
- [ ] Insecure deserialization
- [ ] Missing input validation at system boundaries

## Performance Issues
- [ ] N+1 database queries in loops
- [ ] Missing database indexes for frequent queries
- [ ] Unbounded result sets (missing LIMIT/pagination)
- [ ] Unnecessary computation in hot paths
- [ ] Memory leaks (event listeners, subscriptions, closures)
- [ ] Large objects in memory (loading full files/datasets)
- [ ] Synchronous I/O blocking event loop
- [ ] Missing caching for expensive operations
- [ ] Redundant API calls
- [ ] Inefficient data structures (array lookup vs hash map)

## Readability Issues
- [ ] Unclear variable/function names
- [ ] Functions doing too many things (>20 lines as heuristic)
- [ ] Deep nesting (>3 levels)
- [ ] Magic numbers/strings without named constants
- [ ] Inconsistent code style within the file
- [ ] Dead code (unreachable, commented-out)
- [ ] Missing error context in catch/except blocks
- [ ] Overly clever code that's hard to understand
- [ ] Copy-pasted code that should be abstracted
- [ ] Inconsistent patterns compared to rest of codebase
