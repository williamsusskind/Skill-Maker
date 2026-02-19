---
name: test-generator
description: Generates comprehensive test cases including unit tests, integration tests, and edge cases with framework-appropriate output. Detects the testing framework from the project and follows existing test patterns. Use when user says "generate tests", "create test cases", "write tests for this", "add test coverage", or "test this function".
argument-hint: "[file or function]"
---

## Generate Tests for $ARGUMENTS

### Step 1: Analyze Target
- Read the file or function specified in $ARGUMENTS
- Identify the language and detect testing framework from project files:
  - JavaScript/TypeScript: Look for jest.config, vitest.config, .mocharc, package.json test script
  - Python: Look for pytest.ini, setup.cfg [tool:pytest], conftest.py, unittest patterns
  - Go: Built-in testing package
  - Rust: Built-in #[cfg(test)] module
  - Java: Look for JUnit, TestNG imports
- Read existing tests in the project to match patterns and style
- Identify all public functions/methods/exports to test

### Step 2: Design Test Cases
Consult references/test-patterns.md for strategies:

For each function/method, create:
- **Happy path tests:** Normal inputs, expected behavior (2-3 per function)
- **Edge case tests:** Boundary values, empty inputs, max values, type boundaries
- **Error tests:** Invalid inputs, missing required fields, expected exceptions
- **Integration tests (if applicable):** Component interactions, API calls

### Step 3: Generate Code
- Write test code matching the detected framework
- Follow existing test file naming conventions
- Use proper setup/teardown (beforeEach, setUp, etc.)
- Mock external dependencies appropriately
- Include descriptive test names that explain what is being tested

### Step 4: Validate
- Check that tests reference the correct imports
- Verify mock patterns match project conventions
- Ensure edge cases cover boundaries identified in Step 2
- Run tests if possible: detect and execute test command

### Step 5: Output
- Write test file(s) to appropriate location
- Report: number of tests, coverage summary, any untestable areas
- Suggest additional manual testing for complex scenarios
