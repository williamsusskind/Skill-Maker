---
name: debug-investigator
description: Methodical debugging using systematic investigation - reproduce, isolate, analyze root cause, and propose fixes. Use when user says "debug this", "investigate this bug", "find the root cause", "why is this failing", or "fix this error".
context: fork
agent: general-purpose
argument-hint: "[error or symptom]"
---

## Debug $ARGUMENTS

### Step 1: Understand the Problem
- Parse the error message or symptom from $ARGUMENTS
- Identify the error type and affected component
- Check if the error message contains a file path and line number

### Step 2: Reproduce
- Find the relevant code by searching for error text, function names, or file paths
- Read the failing code and its context
- Identify the execution path that leads to the error
- Check recent changes: `git log --oneline -10 -- <relevant-files>`

### Step 3: Isolate
Use references/debug-methodology.md to systematically narrow down:
- Binary search: comment out code halves to isolate
- Input variation: what inputs trigger vs don't trigger the error
- Dependency check: are all imports/dependencies correct and available
- State inspection: what is the state at the point of failure

### Step 4: Root Cause Analysis
Common root causes to check:
- **State bugs:** Variable has unexpected value at point of use
- **Timing bugs:** Race condition, async ordering, stale closure
- **Integration bugs:** API contract mismatch, schema change, version incompatibility
- **Environment bugs:** Missing env var, wrong config, path issue
- **Logic bugs:** Wrong algorithm, incorrect condition, off-by-one

### Step 5: Propose Fix
- Explain the root cause clearly
- Propose a minimal fix with code
- Explain why the fix works
- Identify any related code that might have the same bug
- Suggest a test to prevent regression
