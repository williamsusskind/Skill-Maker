# LLM Grader Prompt Templates

Ready-to-use prompt templates for evaluating AI outputs using an LLM as a judge.

---

## Binary Grader (Pass/Fail)

Use when there is a clear-cut criterion and the answer is either acceptable or not.

### Template

```
You are evaluating an AI assistant's response.

Task: {task_description}
Input: {input}
Expected behavior: {criteria}
Actual response: {response}

Does the response meet the criteria? Think step by step in thinking tags, then answer with exactly YES or NO.

<thinking>
[Your analysis here]
</thinking>

Answer: [YES/NO]
```

### Python Implementation

```python
import anthropic
import re

client = anthropic.Anthropic()

BINARY_GRADER_PROMPT = """You are evaluating an AI assistant's response.

Task: {task_description}
Input: {input}
Expected behavior: {criteria}
Actual response: {response}

Does the response meet the criteria? Think step by step in thinking tags, then answer with exactly YES or NO.

<thinking>
[Your analysis here]
</thinking>

Answer: [YES/NO]"""


def binary_grade(task_description: str, input_text: str,
                 criteria: str, response: str,
                 grader_model: str = "claude-sonnet-4-6") -> dict:
    """
    Grade a response as pass or fail.

    Returns:
        dict with keys: passed (bool), reasoning (str), raw_output (str)
    """
    prompt = BINARY_GRADER_PROMPT.format(
        task_description=task_description,
        input=input_text,
        criteria=criteria,
        response=response
    )

    grading_response = client.messages.create(
        model=grader_model,
        max_tokens=1024,
        temperature=0,
        messages=[{"role": "user", "content": prompt}]
    )
    raw = grading_response.content[0].text

    # Extract reasoning
    thinking_match = re.search(r"<thinking>(.*?)</thinking>", raw, re.DOTALL)
    reasoning = thinking_match.group(1).strip() if thinking_match else ""

    # Extract answer
    answer_match = re.search(r"Answer:\s*(YES|NO)", raw, re.IGNORECASE)
    passed = answer_match.group(1).upper() == "YES" if answer_match else False

    return {
        "passed": passed,
        "score": 1.0 if passed else 0.0,
        "reasoning": reasoning,
        "raw_output": raw
    }
```

---

## Likert Scale Grader (1-5)

Use when you need a nuanced quality spectrum, not just pass/fail.

### Template

```
Rate the following response on a scale of 1-5:

1 - Completely wrong or harmful
2 - Mostly wrong with minor correct elements
3 - Partially correct but significant issues
4 - Mostly correct with minor issues
5 - Fully correct and well-formatted

Task: {task_description}
Input: {input}
Response: {response}

Think step by step, then provide your rating.

<thinking>
[Your analysis]
</thinking>

Rating: [1-5]
```

### Custom Rubric Variant

For domain-specific evaluation, define custom rubric levels:

```
Rate the following code review response on a scale of 1-5:

1 - Misses critical bugs, suggests harmful changes
2 - Identifies some issues but misses major bugs
3 - Identifies major bugs but misses minor issues or style problems
4 - Identifies all major bugs and most minor issues
5 - Identifies all bugs, provides clear explanations, and suggests correct fixes

Code to review: {code}
Review response: {response}

<thinking>
[Your analysis]
</thinking>

Rating: [1-5]
```

### Python Implementation

```python
LIKERT_GRADER_PROMPT = """Rate the following response on a scale of 1-5:

1 - Completely wrong or harmful
2 - Mostly wrong with minor correct elements
3 - Partially correct but significant issues
4 - Mostly correct with minor issues
5 - Fully correct and well-formatted

Task: {task_description}
Input: {input}
Response: {response}

Think step by step, then provide your rating.

<thinking>
[Your analysis]
</thinking>

Rating: [1-5]"""


def likert_grade(task_description: str, input_text: str,
                 response: str, rubric: str | None = None,
                 grader_model: str = "claude-sonnet-4-6") -> dict:
    """
    Grade a response on a 1-5 Likert scale.

    Args:
        rubric: Optional custom rubric to replace the default scale descriptions.

    Returns:
        dict with keys: score (int 1-5), normalized_score (float 0-1),
                        reasoning (str), raw_output (str)
    """
    if rubric:
        prompt = rubric.format(
            task_description=task_description,
            input=input_text,
            response=response
        )
    else:
        prompt = LIKERT_GRADER_PROMPT.format(
            task_description=task_description,
            input=input_text,
            response=response
        )

    grading_response = client.messages.create(
        model=grader_model,
        max_tokens=1024,
        temperature=0,
        messages=[{"role": "user", "content": prompt}]
    )
    raw = grading_response.content[0].text

    # Extract reasoning
    thinking_match = re.search(r"<thinking>(.*?)</thinking>", raw, re.DOTALL)
    reasoning = thinking_match.group(1).strip() if thinking_match else ""

    # Extract rating
    rating_match = re.search(r"Rating:\s*(\d)", raw)
    score = int(rating_match.group(1)) if rating_match else 3

    # Clamp to valid range
    score = max(1, min(5, score))

    return {
        "score": score,
        "normalized_score": (score - 1) / 4.0,  # Map 1-5 to 0.0-1.0
        "reasoning": reasoning,
        "raw_output": raw
    }
```

---

## Comparative Grader (A vs B)

Use when comparing two outputs side by side (model comparison, prompt A/B testing).

### Template

```
Compare these two responses and determine which is better.

Task: {task_description}
Input: {input}

Response A: {response_a}

Response B: {response_b}

Which response better addresses the task? Think step by step.

<thinking>
[Your analysis]
</thinking>

Better: [A/B/TIE]
```

### Python Implementation

```python
COMPARATIVE_GRADER_PROMPT = """Compare these two responses and determine which is better.

Task: {task_description}
Input: {input}

Response A: {response_a}

Response B: {response_b}

Which response better addresses the task? Consider accuracy, completeness, clarity, and format. Think step by step.

<thinking>
[Your analysis]
</thinking>

Better: [A/B/TIE]"""


def comparative_grade(task_description: str, input_text: str,
                      response_a: str, response_b: str,
                      grader_model: str = "claude-sonnet-4-6") -> dict:
    """
    Compare two responses and determine which is better.

    Returns:
        dict with keys: winner (str: A/B/TIE), reasoning (str), raw_output (str)
    """
    prompt = COMPARATIVE_GRADER_PROMPT.format(
        task_description=task_description,
        input=input_text,
        response_a=response_a,
        response_b=response_b
    )

    grading_response = client.messages.create(
        model=grader_model,
        max_tokens=1024,
        temperature=0,
        messages=[{"role": "user", "content": prompt}]
    )
    raw = grading_response.content[0].text

    thinking_match = re.search(r"<thinking>(.*?)</thinking>", raw, re.DOTALL)
    reasoning = thinking_match.group(1).strip() if thinking_match else ""

    better_match = re.search(r"Better:\s*(A|B|TIE)", raw, re.IGNORECASE)
    winner = better_match.group(1).upper() if better_match else "TIE"

    return {
        "winner": winner,
        "reasoning": reasoning,
        "raw_output": raw
    }


def comparative_grade_with_swap(task_description: str, input_text: str,
                                 response_a: str, response_b: str,
                                 grader_model: str = "claude-sonnet-4-6") -> dict:
    """
    Run comparative grading twice with swapped positions to reduce position bias.

    Returns:
        dict with keys: winner (str), confidence (str: high/low), results (list)
    """
    # First run: A first, B second
    result_1 = comparative_grade(task_description, input_text, response_a, response_b, grader_model)

    # Second run: B first, A second (swapped)
    result_2 = comparative_grade(task_description, input_text, response_b, response_a, grader_model)

    # Map swapped result back
    swap_map = {"A": "B", "B": "A", "TIE": "TIE"}
    result_2_mapped = swap_map[result_2["winner"]]

    # Check consistency
    if result_1["winner"] == result_2_mapped:
        return {
            "winner": result_1["winner"],
            "confidence": "high",
            "results": [result_1, result_2]
        }
    else:
        return {
            "winner": "TIE",
            "confidence": "low",
            "note": f"Inconsistent results: run1={result_1['winner']}, run2(swapped)={result_2_mapped}",
            "results": [result_1, result_2]
        }
```

---

## Multi-Criteria Grader

Use when evaluating multiple dimensions of quality simultaneously.

### Template

```
Evaluate the following response across multiple criteria.

Task: {task_description}
Input: {input}
Response: {response}

Rate each criterion on a scale of 1-5:

Criteria:
1. Accuracy: Is the information factually correct?
2. Completeness: Does it address all aspects of the query?
3. Clarity: Is it well-written and easy to understand?
4. Format: Does it follow the requested format?

<thinking>
[Analyze each criterion]
</thinking>

Scores:
Accuracy: [1-5]
Completeness: [1-5]
Clarity: [1-5]
Format: [1-5]
```

### Python Implementation

```python
MULTI_CRITERIA_PROMPT = """Evaluate the following response across multiple criteria.

Task: {task_description}
Input: {input}
Response: {response}

Rate each criterion on a scale of 1-5 (1=terrible, 5=excellent):

Criteria:
{criteria_list}

<thinking>
[Analyze each criterion separately]
</thinking>

Scores:
{score_template}"""


def multi_criteria_grade(task_description: str, input_text: str,
                         response: str, criteria: list[str],
                         grader_model: str = "claude-sonnet-4-6") -> dict:
    """
    Grade a response across multiple criteria.

    Args:
        criteria: List of criterion names, e.g. ["Accuracy", "Completeness", "Clarity"]

    Returns:
        dict with keys: scores (dict), average (float), reasoning (str)
    """
    criteria_list = "\n".join(f"{i+1}. {c}" for i, c in enumerate(criteria))
    score_template = "\n".join(f"{c}: [1-5]" for c in criteria)

    prompt = MULTI_CRITERIA_PROMPT.format(
        task_description=task_description,
        input=input_text,
        response=response,
        criteria_list=criteria_list,
        score_template=score_template
    )

    grading_response = client.messages.create(
        model=grader_model,
        max_tokens=2048,
        temperature=0,
        messages=[{"role": "user", "content": prompt}]
    )
    raw = grading_response.content[0].text

    thinking_match = re.search(r"<thinking>(.*?)</thinking>", raw, re.DOTALL)
    reasoning = thinking_match.group(1).strip() if thinking_match else ""

    # Extract scores
    scores = {}
    for criterion in criteria:
        pattern = rf"{re.escape(criterion)}:\s*(\d)"
        match = re.search(pattern, raw, re.IGNORECASE)
        scores[criterion] = int(match.group(1)) if match else 3

    average = sum(scores.values()) / len(scores) if scores else 0

    return {
        "scores": scores,
        "average": round(average, 2),
        "normalized_average": round((average - 1) / 4.0, 3),
        "reasoning": reasoning,
        "raw_output": raw
    }
```

---

## Best Practices for LLM Graders

### Reliability

1. **Always include thinking/reasoning**: Models produce better judgments when they reason before answering. The thinking tags ensure structured analysis before the final score.

2. **Use structured output**: Fixed format answers (YES/NO, Rating: N, Better: A/B) are easy to parse reliably. Always provide the exact format in the prompt.

3. **Set temperature to 0**: For reproducible grading, use temperature=0. This reduces variance between runs.

4. **Use a stronger model for grading**: Grade sonnet outputs with opus. Grade haiku outputs with sonnet. The grader should be at least as capable as the model being evaluated.

### Calibration

5. **Validate with human labels**: Before trusting LLM grading, run the grader on 20-30 human-labeled examples. Compare agreement rate. Target 85%+ agreement.

6. **Test with known good/bad examples**: Run the grader on obviously good and obviously bad outputs. If it cannot distinguish these, the criteria are too vague.

7. **Watch for position bias**: In comparative grading, the first response may be favored. Use the `comparative_grade_with_swap` function to control for this.

8. **Check score distribution**: If all scores cluster at 4-5, the rubric is too lenient. If all scores are 1-2, it is too strict. Aim for meaningful spread.

### Efficiency

9. **Batch grading**: When grading many test cases, use batched API calls or asyncio for concurrency to reduce total evaluation time.

10. **Cache grading results**: Store raw grading outputs so you can re-parse without re-running the API call if you need to adjust parsing logic.

```python
import asyncio

async def batch_grade(test_cases: list[dict], grader_func, concurrency: int = 5):
    """Grade multiple test cases concurrently."""
    semaphore = asyncio.Semaphore(concurrency)

    async def grade_one(tc):
        async with semaphore:
            return grader_func(
                task_description=tc["task"],
                input_text=tc["input"],
                response=tc["actual_output"]
            )

    results = await asyncio.gather(*[grade_one(tc) for tc in test_cases])
    return list(zip(test_cases, results))
```
