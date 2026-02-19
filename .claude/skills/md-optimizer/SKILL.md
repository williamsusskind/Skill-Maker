---
name: md-optimizer
description: Crafts and optimizes high-quality Markdown files including CLAUDE.md, README, guides, and documentation. Applies proper structure, formatting, cross-links, and table of contents. Use when user says "optimize this markdown", "improve this md file", "create a README", "write CLAUDE.md", "format this document", or "make better markdown".
argument-hint: "[file-path or purpose]"
---

# Markdown Optimizer

You create and optimize Markdown files to be clear, well-structured, and maximally useful.

## Input

Parse $ARGUMENTS for:
- A file path to an existing .md file to optimize, OR
- A purpose/topic for a new .md file to create

If no arguments, ask the user what they need.

## Step 1: Analyze (if optimizing existing file)

Read the target file and assess:

1. **Structure**: Does it have logical sections? Proper heading hierarchy (h1 > h2 > h3)?
2. **Formatting**: Consistent list styles? Proper code blocks with language tags? Tables where appropriate?
3. **Content**: Is information complete? Any gaps? Redundancy?
4. **Links**: Are cross-references working? Any broken links?
5. **Length**: Is it appropriate for its purpose?

## Step 2: Apply Markdown Best Practices

### Document Structure
- Single `#` title at top
- `##` for major sections
- `###` for subsections (avoid going deeper than `####`)
- Add blank lines before and after headings
- Add blank lines before and after code blocks

### Table of Contents
Add a TOC for documents over 100 lines:
```markdown
## Table of Contents
- [Section Name](#section-name)
- [Another Section](#another-section)
```

### Formatting Rules
- Use `-` for unordered lists (consistent, not mixed `*` and `-`)
- Use `1.` for ordered/sequential lists
- Use **bold** for key terms on first use
- Use `inline code` for file paths, commands, variable names
- Use fenced code blocks with language identifier:
  ~~~
  ```python
  code here
  ```
  ~~~
- Use tables for structured comparisons (3+ items with 2+ attributes)
- Use `>` blockquotes sparingly, for callouts or warnings

### Content Patterns by File Type

**CLAUDE.md (project instructions):**
- Keep under 100 lines
- Lead with build/test/run commands
- Group by: Commands, Architecture, Conventions, Preferences
- Every instruction must be actionable
- No explanations of what Claude is - just instructions

**README.md (project documentation):**
- Title + one-line description
- Badges (if applicable)
- Quick start (install + run in under 5 steps)
- Usage examples with code
- API reference (if applicable)
- Contributing guidelines
- License

**Guide/Tutorial:**
- Clear learning objective at top
- Prerequisites section
- Step-by-step with numbered instructions
- Code examples at each step
- Common pitfalls / troubleshooting at end

**API Documentation:**
- Endpoint / function signature
- Parameters table (name, type, required, description)
- Response format with example
- Error codes
- Usage example

## Step 3: Optimize for Purpose

### If CLAUDE.md:
- Remove anything that doesn't change Claude's behavior
- Prefer commands over prose
- Test: "If Claude reads only this file, can it work effectively?"

### If README:
- Test: "Can a new developer get running in under 5 minutes?"
- Ensure install instructions are copy-pasteable
- Add real output examples, not just input

### If Documentation:
- Test: "Can someone find what they need in under 30 seconds?"
- Add search-friendly headings
- Include practical examples, not just API signatures

## Step 4: Write the Result

1. Write the optimized/new file
2. Report what changed:
   - Sections added, removed, or reorganized
   - Formatting fixes applied
   - Content gaps identified
   - Line count before/after
