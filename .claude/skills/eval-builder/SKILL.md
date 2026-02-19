---
name: eval-builder
description: Creates evaluation suites for AI outputs with test case generation, scoring rubrics (exact match, regex, cosine similarity, LLM-based grading), and automated eval loops. Use when user says "build evaluations", "create eval suite", "test AI outputs", "evaluate prompts", or "build evals".
argument-hint: "[task-type or eval-criteria]"
---

# Eval Builder

Create comprehensive evaluation suites for testing and measuring AI output quality.

## Step 1: Define Eval Scope

Parse `$ARGUMENTS` to determine what is being evaluated and how.

Identify the evaluation target:
- **Prompt evaluation**: Testing different prompts for the same task
- **Model evaluation**: Comparing outputs across models
- **Agent evaluation**: End-to-end testing of agentic workflows
- **Tool evaluation**: Testing tool calling accuracy and reliability

Define success criteria (pick all that apply):
- **Accuracy**: Is the output factually correct?
- **Format**: Does the output match expected structure?
- **Safety**: Does the output avoid harmful content?
- **Relevance**: Does the output address the input?
- **Completeness**: Does the output cover all required aspects?
- **Consistency**: Are outputs stable across similar inputs?

Ask the user to clarify if `$ARGUMENTS` does not make the target and criteria clear.

## Step 2: Design Test Cases

Consult `references/eval-test-cases.md` for comprehensive guidance.

Generate a diverse test suite following this distribution:
- **60% happy path**: Normal, expected inputs that represent real-world usage
- **25% edge cases**: Boundary conditions, unusual but valid inputs
- **15% adversarial**: Malformed inputs, injection attempts, off-topic queries

Minimum test suite size: **20-50 test cases**

Each test case must include:
- Unique ID
- Input (the prompt or query)
- Expected output or scoring criteria
- Category (happy_path, edge_case, adversarial)
- Tags for filtering and analysis

Generate test cases programmatically using Claude when appropriate, but always review for quality and diversity.

## Step 3: Choose Scoring Method

Consult `references/eval-methods.md` for implementation details.

Select scoring method(s) based on the output type:

| Output Type | Recommended Method |
|-------------|-------------------|
| Deterministic (exact answers) | Exact match, case-insensitive match |
| Structured format (JSON, dates) | Regex match, schema validation |
| Free-form text (summaries) | Cosine similarity, ROUGE-L, LLM grading |
| Classification | Exact match + confusion matrix |
| Quality judgment | LLM-based Likert scale (1-5) |
| Comparison (A vs B) | LLM-based comparative grading |

Multiple scoring methods can be combined. For example, check format with regex AND quality with LLM grading.

## Step 4: Build Eval Script

Generate a complete evaluation script that includes:

1. **Test case loader**: Read test cases from JSON file
2. **Model caller**: Send each test input to the model/prompt being evaluated
3. **Scorer**: Apply chosen scoring method(s) to each output
4. **Aggregator**: Compute summary statistics (mean score, pass rate, category breakdown)
5. **Reporter**: Output results in a readable format (console table + JSON)

Consult `references/eval-graders.md` for LLM grader prompt templates when using LLM-based scoring.

### Eval Script Structure

```
eval_suite/
  eval_runner.py       # Main evaluation script
  test_cases.json      # Test case definitions
  config.py            # Model, scoring, and threshold configuration
  results/             # Output directory for eval results
    results_TIMESTAMP.json
```

### Key Implementation Details

- Run evaluations deterministically (temperature=0 for model calls)
- Include timing information per test case
- Support filtering by category or tags
- Calculate confidence intervals for aggregate scores
- Save raw outputs alongside scores for debugging

## Step 5: Run Initial Eval (Iterative Refinement)

After generating the eval suite, offer to run an initial evaluation:

1. Execute the eval suite against the current prompt/model
2. Analyze results for patterns:
   - Which categories have lowest scores?
   - Are there systematic failure modes?
   - Do adversarial inputs reveal vulnerabilities?
3. Identify weak areas and suggest improvements:
   - Prompt modifications for common failures
   - Additional test cases for uncovered scenarios
   - System prompt adjustments for safety issues
4. Re-run after changes to measure improvement

Track eval results over time to detect regressions.

## Step 6: Output

Deliver the following files to the user:

1. **eval_runner.py**: Complete evaluation script with all scoring methods
2. **test_cases.json**: Full test suite with 20-50 test cases
3. **config.py**: Configuration for models, thresholds, and scoring weights
4. **Instructions**: How to run the eval, interpret results, and add new test cases

### Interpretation Guide

Include in the output:
- What each metric means
- Suggested pass/fail thresholds
- How to update test cases when requirements change
- When to re-run evaluations (after prompt changes, model upgrades, new features)

### Output Checklist

Before delivering, verify:

- [ ] Test cases cover happy path, edge cases, and adversarial inputs
- [ ] At least 20 test cases are included
- [ ] Scoring method matches the output type
- [ ] Eval script runs without modification
- [ ] Results include per-case scores and aggregate statistics
- [ ] Configuration is externalized (easy to adjust thresholds)
- [ ] Instructions explain how to run and interpret results
