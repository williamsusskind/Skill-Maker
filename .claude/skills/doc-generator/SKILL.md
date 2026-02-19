---
name: doc-generator
description: Generates documentation from code including API docs, README sections, and architecture docs using a draft-validate-polish workflow. Use when user says "generate docs", "document this code", "create API documentation", "write README", or "document this project".
argument-hint: "[file-or-directory]"
---

# Documentation Generator

Generate high-quality documentation from source code using an iterative draft-validate-polish workflow.

## Pass 1: Analyze and Draft

### Scope the Target

Determine what to document based on input:

- **If `$ARGUMENTS` is a file path:** Document that single file's exports, classes, functions, and API surface.
- **If `$ARGUMENTS` is a directory path:** Document the module or package as a whole, covering all public interfaces.
- **If no argument provided:** Generate project-level documentation (README and architecture overview).

### Read and Analyze Source Code

1. Read the target file(s) completely.
2. Identify the language and any doc comment conventions already in use.
3. Extract all public interfaces:
   - Exported functions and their signatures (parameters, return types)
   - Exported classes, their constructors, public methods, and properties
   - Exported constants, types, interfaces, enums
   - API endpoints (route, method, parameters, response shape)
4. Look for existing usage patterns:
   - Read test files that exercise the target code
   - Check for existing examples in the codebase
   - Look at how other files import and use the target
5. Note dependencies and prerequisites.

### Draft Documentation

Select the appropriate template from `references/doc-templates.md` based on the scope:

- **Single file/module:** Use the API Documentation template
- **Project (no argument):** Use the README template
- **Architecture request:** Use the Architecture Document template

Write the first draft following the template structure. Include:
- All public functions, classes, and types
- Parameter descriptions inferred from names, types, and usage
- Return value descriptions
- Code examples based on test files or common usage patterns
- Installation/setup if documenting a project

## Pass 2: Validate

Review the draft against the actual source code:

1. **Completeness check:** Verify every public export is documented. Use Grep to find all exports and compare against the draft.
2. **Accuracy check:** Confirm each parameter description matches the actual type and usage. Re-read function bodies if parameter purpose is unclear.
3. **Example correctness:** Verify all code examples use correct syntax, correct function names, and correct parameter order. Examples must be runnable.
4. **Cross-reference check:** Ensure all referenced files, functions, and types actually exist. Use Glob to verify file paths.
5. **Freshness check:** Compare documented behavior against current code. Flag anything that looks like it may have changed since comments were last updated.

List all issues found. Do not fix them yet; just catalog them.

## Pass 3: Polish

Fix all issues identified in Pass 2, then apply finishing touches:

1. **Fix all validation issues** from the catalog above.
2. **Consistent formatting:**
   - Headings follow a logical hierarchy (h1 > h2 > h3)
   - Code blocks specify the language for syntax highlighting
   - Tables are properly aligned
   - Lists use consistent style (all bullets or all numbers)
3. **Consistent terminology:** Same concept uses the same word throughout.
4. **Table of contents:** Add one if the document has more than 3 top-level sections.
5. **Readability pass:**
   - Break long paragraphs (keep to 3-4 sentences max)
   - Use bold for key terms on first introduction
   - Add blank lines between sections for visual clarity
6. **Missing context:** Add installation steps, prerequisites, or environment setup if the reader would need them.

## Output

1. Write the documentation to the appropriate location:
   - API docs: alongside the source file or in `docs/`
   - README: project root as `README.md`
   - Architecture: `docs/architecture.md`
2. Report to the user:
   - What was documented (list of files, functions, classes)
   - Documentation location
   - Any gaps found (undocumented internals, unclear behavior, missing types)
   - Suggestions for improving code to be more self-documenting

## Notes

- Prefer documenting public API only. Internal/private functions get brief inline comments, not full documentation.
- Match existing documentation style in the project when present.
- Do not fabricate behavior. If a function's purpose is unclear, say so rather than guessing.
- When documenting TypeScript, leverage type information heavily since types are documentation.
- For Python, generate Google-style docstrings unless the project already uses another style.
