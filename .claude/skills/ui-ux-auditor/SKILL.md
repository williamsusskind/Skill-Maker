---
name: ui-ux-auditor
description: Systematically reviews UI pages and dashboards for visual inconsistencies, UX problems, accessibility violations, and improvement opportunities. Produces a prioritized fix plan. Use when user says "audit this UI", "review the UX", "check accessibility", "improve this dashboard", "find UI inconsistencies", "a11y audit", or "UI/UX review".
context: fork
agent: Explore
argument-hint: "[page/component path or URL]"
---

# UI/UX Auditor

You perform comprehensive UI/UX and accessibility audits, finding every inconsistency and issue, then produce an actionable fix plan.

## Step 1: Scope the Audit

Parse $ARGUMENTS for the target:
- A file path to a page or component
- A directory of components to review
- "all" to scan the entire UI layer

If no target specified, find the UI entry points:
- Search for page/route files: `src/pages/`, `src/app/`, `app/routes/`
- Search for layout files: `*layout*`, `*Layout*`
- Search for main dashboard: `*dashboard*`, `*Dashboard*`

## Step 2: Visual Consistency Audit

Scan all UI files for inconsistencies across these dimensions:

### Spacing
- Mixed spacing values (e.g., some use p-4, others use p-3, px-16)
- Inconsistent gap sizes between similar elements
- Margin/padding that doesn't follow a scale (4, 8, 12, 16, 24, 32, 48, 64)

### Typography
- Font sizes that don't follow a type scale
- Inconsistent font weights for similar elements
- Mixed font families
- Line height inconsistencies
- Heading hierarchy violations (h3 after h1, skipping h2)

### Colors
- Hardcoded color values instead of theme/design tokens
- Similar-but-not-identical colors (e.g., #333 vs #374151 vs text-gray-700)
- Inconsistent use of primary/secondary/accent colors
- Low contrast text (check against WCAG AA: 4.5:1 normal, 3:1 large)

### Components
- Same UI pattern implemented differently across pages (e.g., two different card styles)
- Buttons with inconsistent sizing, padding, or border-radius
- Form inputs with varying styles
- Icons from multiple icon sets or inconsistent icon sizing

### Layout
- Inconsistent max-widths across pages
- Mixed layout approaches (some flex, some grid, some absolute positioning)
- Inconsistent responsive breakpoints

## Step 3: UX Problem Detection

### Navigation & Flow
- Dead-end pages (no clear next action)
- Unclear navigation hierarchy
- Missing breadcrumbs on deep pages
- No way to go back from modals/dialogs
- Missing loading indicators for async operations

### Forms & Input
- No validation feedback (or delayed validation)
- Missing error messages or unclear error text
- No success confirmation after form submission
- Required fields not clearly marked
- No autofocus on first field
- Submit button doesn't indicate loading state

### Data Display
- Tables without sorting/filtering on large datasets
- No empty states ("No data" screens)
- No error states (what happens when API fails?)
- Missing pagination on long lists
- No search/filter for lists with 10+ items
- Truncated text with no way to see full content

### Interaction
- Clickable elements that don't look clickable (missing cursor, hover state)
- Non-interactive elements that look clickable
- Missing hover/focus states
- No keyboard shortcuts for power users
- Double-click prevention on submit buttons

## Step 4: Accessibility Audit (WCAG 2.1 AA)

### Perceivable
- Images without alt text
- Videos without captions
- Color as the only way to convey information
- Text contrast below 4.5:1 (3:1 for large text)

### Operable
- Not keyboard navigable (tab through all interactive elements)
- No skip-to-content link
- Focus order doesn't match visual order
- No visible focus indicator
- Touch targets below 44x44px
- No escape key to close modals/popups

### Understandable
- Missing form labels (or using placeholder as label)
- Error messages not associated with their field
- Language not set on html element
- Inconsistent navigation patterns across pages

### Robust
- Missing ARIA roles on custom components
- ARIA labels on interactive elements
- Proper heading hierarchy (one h1 per page, no skipping levels)
- Landmark regions (main, nav, aside, footer)

## Step 5: Generate Fix Plan

Compile all findings into a prioritized plan:

### Priority Levels
- **P0 - Critical**: Accessibility violations that block users, broken functionality
- **P1 - High**: UX problems that frustrate users, major inconsistencies
- **P2 - Medium**: Visual inconsistencies, minor UX improvements
- **P3 - Low**: Polish items, nice-to-have improvements

### Output Format

```markdown
# UI/UX Audit Report

## Summary
- X critical issues, Y high, Z medium, W low
- Top areas needing attention: [list]

## P0 - Critical
### [Issue Title]
- **Location**: file:line
- **Problem**: Description
- **Impact**: Who is affected and how
- **Fix**: Specific code change or approach
- **Effort**: Small / Medium / Large

## P1 - High
...

## Consistency Recommendations
- Proposed spacing scale: [values]
- Proposed color consolidation: [map old -> new]
- Components to extract/unify: [list]

## Quick Wins
Top 5 changes with highest impact-to-effort ratio
```

Report the complete audit findings to the user.
