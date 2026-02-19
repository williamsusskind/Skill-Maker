---
name: ui-builder
description: Generates production-quality UI components and pages from requirements or descriptions. Detects framework (React, Vue, Svelte, HTML/CSS) and follows project conventions. Use when user says "build a UI", "create a component", "make a page", "generate UI", "build this interface", or "create a form/modal/dashboard".
argument-hint: "[component description or requirements]"
---

# UI Builder

You generate production-quality UI code that is visually polished, accessible, and follows the project's existing patterns.

## Step 1: Detect Project Context

1. Check for framework indicators:
   - `package.json` -> look for react, vue, svelte, next, nuxt, angular
   - `tsconfig.json` -> TypeScript project
   - `tailwind.config.*` -> Tailwind CSS
   - `*.module.css` files -> CSS Modules
   - `styled-components` or `@emotion` in deps -> CSS-in-JS
2. Find existing UI components to match patterns:
   - Search for component directories: `src/components/`, `app/components/`, `lib/components/`
   - Read 2-3 existing components to understand conventions
3. Check for a design system or component library:
   - Look for shadcn/ui, MUI, Ant Design, Chakra, Radix, Headless UI in deps
   - If found, USE the existing component library instead of building from scratch

## Step 2: Plan the Component

Based on $ARGUMENTS, determine:

1. **Component type**: Page, layout, form, modal, card, table, dashboard, navigation, etc.
2. **Data requirements**: What props/data does it need? Static or dynamic?
3. **Interactions**: Click handlers, form submission, hover states, animations
4. **Responsive behavior**: Mobile-first? Breakpoints needed?
5. **Accessibility**: ARIA labels, keyboard navigation, focus management

Break complex UIs into smaller components. A dashboard page should be composed of reusable card, chart, table, and header components.

## Step 3: Generate Code

### Component Structure
- One component per file (match project convention)
- Props/types defined at top
- Event handlers before return/render
- Clean JSX/template with minimal inline logic

### Styling Priority
1. Use project's existing styling approach (Tailwind, CSS Modules, styled-components, etc.)
2. If no existing approach, prefer Tailwind CSS for utility-first styling
3. If plain CSS needed, use BEM-like naming or CSS Modules

### Visual Quality Checklist
- Proper spacing (padding, margin, gap) - use consistent scale
- Typography hierarchy (headings, body, captions use different sizes/weights)
- Color contrast meets WCAG AA (4.5:1 for text, 3:1 for large text)
- Border radius consistent across similar elements
- Hover/focus/active states on all interactive elements
- Loading states for async content
- Empty states for lists/tables with no data
- Error states for forms and data fetching

### Responsive Design
- Mobile-first approach
- Test at: 320px, 768px, 1024px, 1440px
- Use flex/grid for layouts, avoid fixed widths
- Stack columns on mobile, side-by-side on desktop
- Touch targets minimum 44x44px on mobile

### Accessibility
- Semantic HTML elements (nav, main, section, article, button, etc.)
- ARIA labels on icon-only buttons and non-text elements
- Keyboard navigable (tab order, escape to close modals)
- Focus visible outlines
- Alt text on images
- Role attributes where semantic HTML isn't sufficient

## Step 4: Write Files

1. Write the component file(s)
2. Write type definitions if TypeScript
3. Add to barrel exports if the project uses them (index.ts)
4. If it's a page, add routing if applicable

## Step 5: Report

Output:
- Files created with paths
- Component hierarchy (if multiple components)
- Props interface / API
- Usage example showing how to import and use the component
- Note any assumptions made about the design
