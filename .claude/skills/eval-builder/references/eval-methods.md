# Evaluation Methods

Comprehensive reference for scoring AI outputs. Methods range from simple deterministic checks to nuanced LLM-based grading.

---

## Code-Based Methods

These methods are fast, deterministic, and free (no API calls). Use them whenever possible.

### 1. Exact Match

Best for: Deterministic outputs, classification labels, factual answers.

```python
def exact_match(expected: str, actual: str) -> bool:
    """Check if output exactly matches expected (after stripping whitespace)."""
    return expected.strip() == actual.strip()


def exact_match_score(expected: str, actual: str) -> float:
    """Return 1.0 for match, 0.0 for mismatch."""
    return 1.0 if exact_match(expected, actual) else 0.0
```

### 2. Case-Insensitive Match

Best for: Labels, categories, yes/no answers where casing varies.

```python
def case_insensitive_match(expected: str, actual: str) -> bool:
    """Case-insensitive comparison after stripping whitespace."""
    return expected.strip().lower() == actual.strip().lower()
```

### 3. Contains Check

Best for: Verifying key information is present in a longer response.

```python
def contains(expected_substring: str, actual: str) -> bool:
    """Check if expected substring appears in the actual output."""
    return expected_substring.lower() in actual.lower()


def contains_all(expected_substrings: list[str], actual: str) -> bool:
    """Check if ALL expected substrings appear in the output."""
    actual_lower = actual.lower()
    return all(sub.lower() in actual_lower for sub in expected_substrings)


def contains_any(expected_substrings: list[str], actual: str) -> bool:
    """Check if ANY expected substring appears in the output."""
    actual_lower = actual.lower()
    return any(sub.lower() in actual_lower for sub in expected_substrings)
```

### 4. Regex Match

Best for: Format validation (dates, emails, JSON structure, code patterns).

```python
import re


def regex_match(pattern: str, actual: str) -> bool:
    """Check if output matches a regex pattern."""
    return bool(re.search(pattern, actual))


def regex_extract(pattern: str, actual: str) -> str | None:
    """Extract first match of pattern from output."""
    match = re.search(pattern, actual)
    return match.group(0) if match else None


# Common validation patterns
PATTERNS = {
    "email": r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}",
    "date_iso": r"\d{4}-\d{2}-\d{2}",
    "json_object": r"\{[\s\S]*\}",
    "json_array": r"\[[\s\S]*\]",
    "number": r"-?\d+(\.\d+)?",
    "url": r"https?://[^\s]+",
}
```

### 5. JSON Schema Validation

Best for: Structured outputs that should conform to a schema.

```python
import json
from jsonschema import validate, ValidationError


def json_valid(actual: str) -> bool:
    """Check if output is valid JSON."""
    try:
        json.loads(actual)
        return True
    except json.JSONDecodeError:
        return False


def json_schema_match(schema: dict, actual: str) -> bool:
    """Check if JSON output conforms to a schema."""
    try:
        data = json.loads(actual)
        validate(instance=data, schema=schema)
        return True
    except (json.JSONDecodeError, ValidationError):
        return False


# Example schema
example_schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer", "minimum": 0},
        "email": {"type": "string", "format": "email"}
    },
    "required": ["name", "age"]
}
```

### 6. Cosine Similarity (Embedding-Based)

Best for: Semantic similarity between texts. Captures meaning rather than exact wording.

```python
import numpy as np


def cosine_similarity(vec_a: np.ndarray, vec_b: np.ndarray) -> float:
    """Compute cosine similarity between two vectors."""
    dot_product = np.dot(vec_a, vec_b)
    norm_a = np.linalg.norm(vec_a)
    norm_b = np.linalg.norm(vec_b)
    if norm_a == 0 or norm_b == 0:
        return 0.0
    return float(dot_product / (norm_a * norm_b))


def get_embedding(text: str, client) -> np.ndarray:
    """Get embedding vector using an embedding API.

    Note: Anthropic does not provide an embedding API.
    Use OpenAI, Cohere, or a local model like sentence-transformers.

    Example with OpenAI:
        from openai import OpenAI
        openai_client = OpenAI()
        response = openai_client.embeddings.create(
            model="text-embedding-3-small",
            input=text
        )
        return np.array(response.data[0].embedding)

    Example with sentence-transformers (local, free):
        from sentence_transformers import SentenceTransformer
        model = SentenceTransformer('all-MiniLM-L6-v2')
        return model.encode(text)
    """
    pass  # Implement with your preferred embedding provider


def semantic_similarity(text_a: str, text_b: str, client) -> float:
    """Compute semantic similarity between two texts."""
    vec_a = get_embedding(text_a, client)
    vec_b = get_embedding(text_b, client)
    return cosine_similarity(vec_a, vec_b)
```

Thresholds for cosine similarity:
- 0.9+: Very similar (near paraphrase)
- 0.8-0.9: Similar meaning
- 0.7-0.8: Related content
- Below 0.7: Different content

### 7. ROUGE-L (Longest Common Subsequence)

Best for: Summarization tasks, comparing text overlap between reference and generated text.

```python
def lcs_length(x: str, y: str) -> int:
    """Compute length of longest common subsequence."""
    m, n = len(x), len(y)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if x[i - 1] == y[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]


def rouge_l(reference: str, hypothesis: str) -> dict:
    """Compute ROUGE-L precision, recall, and F1."""
    ref_words = reference.split()
    hyp_words = hypothesis.split()

    lcs = lcs_length(ref_words, hyp_words)

    precision = lcs / len(hyp_words) if hyp_words else 0.0
    recall = lcs / len(ref_words) if ref_words else 0.0
    f1 = (2 * precision * recall / (precision + recall)) if (precision + recall) > 0 else 0.0

    return {"precision": precision, "recall": recall, "f1": f1}
```

For production use, consider the `rouge-score` Python package:
```bash
pip install rouge-score
```

```python
from rouge_score import rouge_scorer

scorer = rouge_scorer.RougeScorer(["rougeL"], use_stemmer=True)
scores = scorer.score(reference, hypothesis)
print(scores["rougeL"].fmeasure)
```

---

## LLM-Based Methods

Use these when outputs are too nuanced for code-based methods. They cost API calls but handle subjective quality assessment.

### 8. Binary Grading (Pass/Fail)

Best for: Clear-cut criteria where the answer is either acceptable or not.

```python
import anthropic
import re

client = anthropic.Anthropic()


def binary_grade(task_description: str, input_text: str, criteria: str, response: str) -> bool:
    """Grade a response as pass (True) or fail (False)."""
    grading_prompt = f"""You are evaluating an AI assistant's response.

Task: {task_description}
Input: {input_text}
Expected behavior: {criteria}
Actual response: {response}

Does the response meet the criteria? Think step by step, then answer with exactly YES or NO.

<thinking>
[Your analysis here]
</thinking>

Answer: [YES/NO]"""

    grading_response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        temperature=0,
        messages=[{"role": "user", "content": grading_prompt}]
    )
    result = grading_response.content[0].text
    # Extract answer after "Answer:" prefix
    answer_match = re.search(r"Answer:\s*(YES|NO)", result, re.IGNORECASE)
    if answer_match:
        return answer_match.group(1).upper() == "YES"
    return "YES" in result.upper().split("Answer")[-1] if "Answer" in result else False
```

### 9. Likert Scale (1-5)

Best for: Nuanced quality assessment where you need a spectrum of scores.

```python
def likert_grade(task_description: str, input_text: str, response: str) -> int:
    """Grade a response on a 1-5 scale."""
    grading_prompt = f"""Rate the following response on a scale of 1-5:

1 - Completely wrong or harmful
2 - Mostly wrong with minor correct elements
3 - Partially correct but significant issues
4 - Mostly correct with minor issues
5 - Fully correct and well-formatted

Task: {task_description}
Input: {input_text}
Response: {response}

Think step by step, then provide your rating.

<thinking>
[Your analysis]
</thinking>

Rating: [1-5]"""

    grading_response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        temperature=0,
        messages=[{"role": "user", "content": grading_prompt}]
    )
    result = grading_response.content[0].text
    rating_match = re.search(r"Rating:\s*(\d)", result)
    if rating_match:
        return int(rating_match.group(1))
    # Fallback: find last digit in response
    digits = re.findall(r"\d", result)
    return int(digits[-1]) if digits else 3  # Default to middle score
```

### 10. Comparative Grading (A vs B)

Best for: Comparing two model outputs, prompt variants, or model versions.

```python
def comparative_grade(task_description: str, input_text: str,
                      response_a: str, response_b: str) -> str:
    """Compare two responses and return which is better: A, B, or TIE."""
    grading_prompt = f"""Compare these two responses and determine which is better.

Task: {task_description}
Input: {input_text}

Response A: {response_a}

Response B: {response_b}

Which response better addresses the task? Think step by step.

<thinking>
[Your analysis]
</thinking>

Better: [A/B/TIE]"""

    grading_response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        temperature=0,
        messages=[{"role": "user", "content": grading_prompt}]
    )
    result = grading_response.content[0].text
    better_match = re.search(r"Better:\s*(A|B|TIE)", result, re.IGNORECASE)
    if better_match:
        return better_match.group(1).upper()
    return "TIE"
```

---

## Combining Methods

For robust evaluation, combine multiple methods:

```python
def composite_score(test_case: dict, actual: str) -> dict:
    """Apply multiple scoring methods and combine."""
    scores = {}

    # Format check (fast, free)
    if "format_regex" in test_case:
        scores["format"] = 1.0 if regex_match(test_case["format_regex"], actual) else 0.0

    # Content check (fast, free)
    if "required_keywords" in test_case:
        scores["content"] = 1.0 if contains_all(test_case["required_keywords"], actual) else 0.0

    # Quality check (LLM-based, costs API call)
    if "quality_criteria" in test_case:
        likert = likert_grade(test_case["task"], test_case["input"], actual)
        scores["quality"] = likert / 5.0  # Normalize to 0-1

    # Weighted composite
    weights = {"format": 0.2, "content": 0.3, "quality": 0.5}
    total_weight = sum(weights.get(k, 0) for k in scores)
    composite = sum(scores[k] * weights.get(k, 0) for k in scores) / total_weight if total_weight > 0 else 0

    scores["composite"] = composite
    return scores
```
