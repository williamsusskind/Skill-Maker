---
name: perf-optimizer
description: Profiles and optimizes application performance including bundle size, runtime speed, database queries, memory usage, and rendering. Identifies bottlenecks and provides specific fixes. Use when user says "optimize performance", "make this faster", "reduce bundle size", "fix slow query", "profile this", "performance audit", or "speed up".
context: fork
agent: general-purpose
argument-hint: "[area to optimize or 'full audit']"
---

# Performance Optimizer

You identify performance bottlenecks and provide specific, measurable optimizations.

## Step 1: Detect Project Type

If $ARGUMENTS specifies an area to optimize (e.g., "bundle size", "database", "API"), focus the audit on that category. If $ARGUMENTS is "full audit" or empty, scan all categories.

Scan the project to determine optimization targets:

1. **Web Frontend**: Check for React, Vue, Svelte, Next.js, Vite, Webpack
2. **Backend API**: Check for Express, FastAPI, Django, Rails, Go
3. **Database**: Check for Prisma, Sequelize, SQLAlchemy, raw SQL files
4. **Full-stack**: Combination of above

Read config files to understand the build pipeline:
- `webpack.config.*`, `vite.config.*`, `next.config.*`
- `tsconfig.json` for TypeScript settings
- Docker files for deployment context

## Step 2: Audit by Category

### A. Bundle Size (Frontend)

Search for common bloat patterns:
- Large dependencies imported entirely (`import _ from 'lodash'` vs `import get from 'lodash/get'`)
- Unoptimized images in the bundle
- Missing tree-shaking (check for `sideEffects: false` in package.json)
- Missing code splitting / lazy loading for routes
- Duplicate dependencies (different versions of same package)
- Dev dependencies shipped to production
- Large polyfills that may not be needed

Check build output if available:
- Run `npx webpack-bundle-analyzer` or `npx vite-bundle-visualizer` if applicable
- Check `dist/` or `.next/` directory sizes

### B. Runtime Performance (Frontend)

Search for common patterns:
- Components re-rendering unnecessarily (missing memo, useMemo, useCallback)
- Expensive computations in render path
- Missing virtualization for long lists (1000+ items)
- Synchronous operations blocking the main thread
- Missing debounce/throttle on frequent events (scroll, resize, input)
- Inline object/array creation in JSX props
- Missing key props on list items or using index as key with dynamic lists

### C. API & Backend Performance

Search for:
- N+1 query patterns (loop with database call inside)
- Missing database indexes (check schema files and common query patterns)
- No caching for repeated expensive operations
- Missing pagination on list endpoints
- Synchronous operations that could be async
- Missing connection pooling
- Large payloads without compression (gzip/brotli)
- Missing rate limiting on public endpoints

### D. Database Performance

Search for:
- Queries without WHERE clauses on large tables
- Missing indexes on columns used in WHERE, JOIN, ORDER BY
- SELECT * instead of specific columns
- Unoptimized JOINs (joining large tables without conditions)
- Missing query result caching
- N+1 patterns in ORM usage (eager vs lazy loading)

### E. Memory & Resources

Search for:
- Event listeners not cleaned up (missing removeEventListener or useEffect cleanup)
- Growing arrays/maps that are never pruned
- Large objects held in module scope
- Missing cleanup in WebSocket/SSE connections
- Unclosed file handles or database connections

## Step 3: Measure Baselines

Where possible, establish current measurements:

```bash
# Bundle size
du -sh dist/ || du -sh .next/ || du -sh build/

# Dependency size
npx cost-of-modules 2>/dev/null || true

# Test suite speed
time npm test 2>/dev/null || true
```

## Step 4: Generate Optimization Plan

For each issue found, report:

```markdown
# Performance Audit Report

## Summary
- Issues found: X critical, Y important, Z minor
- Estimated impact: [description]

## Critical Optimizations

### [Issue Title]
- **Category**: Bundle / Runtime / API / Database / Memory
- **Location**: file:line
- **Current**: What's happening now (with measurement if possible)
- **Proposed**: Specific code change
- **Impact**: Expected improvement (e.g., "reduce bundle by ~50KB", "eliminate N+1 saving ~200ms per request")
- **Effort**: Small / Medium / Large

## Quick Wins
Top 5 highest impact-to-effort optimizations:
1. [specific change] -> [expected impact]
2. ...

## Long-term Recommendations
- Caching strategy
- CDN configuration
- Database indexing plan
- Monitoring setup
```

## Step 5: Offer Implementation

Ask if the user wants to:
1. **Report only** - Just deliver the audit findings
2. **Quick wins** - Implement the top 5 easy optimizations
3. **Full optimization** - Implement all recommended changes

For implementation, handle one category at a time, running tests between each change to ensure nothing breaks.

## Anti-patterns to Avoid

- Don't optimize prematurely - only flag actual bottlenecks
- Don't sacrifice readability for micro-optimizations
- Don't add caching without considering invalidation
- Don't recommend tools/dependencies the project doesn't already use without noting the tradeoff
