# 9 Anthropic Prompt Engineering Techniques

These techniques are listed in priority order. Apply from the top down, skipping only when a technique is clearly irrelevant to the task.

---

## 1. Give Claude a Role

**When to use:** Always. Every prompt benefits from a clear persona.

**How:** Set a role in the system prompt or at the start of the user message that establishes expertise, tone, and perspective.

**Example:**
```
System: You are a senior security engineer with 15 years of experience in application security. You specialize in identifying OWASP Top 10 vulnerabilities in web applications. You are thorough, precise, and always explain the risk level and remediation steps for each finding.
```

**Common mistakes:**
- Role is too vague ("You are a helpful assistant")
- Role contradicts the task ("You are a creative writer" for a data analysis task)
- Role is missing entirely, leaving Claude to guess the expected expertise level

---

## 2. Use XML Tags

**When to use:** Any prompt with multiple sections, structured input, or structured output. Essential for complex prompts.

**How:** Wrap distinct sections in descriptive XML tags. See references/xml-patterns.md for full patterns.

**Example:**
```
<instructions>
Analyze the following code for security vulnerabilities.
</instructions>

<code>
{{USER_CODE}}
</code>

<output_format>
For each vulnerability found, provide:
- Severity (Critical/High/Medium/Low)
- Location (file and line)
- Description
- Remediation
</output_format>
```

**Common mistakes:**
- Inconsistent tag names (mixing `<input>` and `<user_input>`)
- Not closing tags
- Over-tagging simple prompts that don't need structure
- Using tags that conflict with HTML/XML reserved names in contexts where they might be parsed

---

## 3. Chain of Thought

**When to use:** Tasks requiring reasoning, analysis, multi-step logic, math, or complex decision-making.

**How:** Ask Claude to think step-by-step. Use `<thinking>` tags to separate reasoning from the final answer.

**Example:**
```
Analyze this business scenario and recommend a strategy.

Before giving your recommendation, think through the problem step by step in <thinking> tags. Consider:
1. What are the key factors?
2. What are the trade-offs?
3. What evidence supports each option?

Then provide your recommendation in <answer> tags.
```

**Common mistakes:**
- Asking for chain-of-thought on simple factual queries (wastes tokens)
- Not providing structure for the thinking (Claude may ramble)
- Forgetting to separate thinking from the final answer
- Not specifying what aspects to think about

---

## 4. Few-Shot Examples

**When to use:** When the desired output format is specific or unusual, when the task is ambiguous, or when Claude's default behavior doesn't match expectations.

**How:** Provide 2-3 complete input/output examples before the actual task. Use `<example>` tags.

**Example:**
```
Convert the following natural language descriptions into SQL queries.

<example>
<input>Show me all users who signed up last month</input>
<output>SELECT * FROM users WHERE created_at >= DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month') AND created_at < DATE_TRUNC('month', CURRENT_DATE);</output>
</example>

<example>
<input>Count orders by status</input>
<output>SELECT status, COUNT(*) as order_count FROM orders GROUP BY status ORDER BY order_count DESC;</output>
</example>

Now convert this:
<input>{{USER_QUERY}}</input>
```

**Common mistakes:**
- Examples are too similar (don't show range of expected behavior)
- Examples contradict each other
- Too many examples (3 is usually enough; more wastes tokens)
- Examples don't match the actual task complexity

---

## 5. Prefill Claude's Response

**When to use:** When you need Claude to start with a specific format, skip preamble, or output in a structured way (JSON, code, etc.).

**How:** In the API, add a partial assistant message that Claude will continue from.

**Example:**
```python
messages = [
    {"role": "user", "content": "List the top 3 risks of this deployment plan..."},
    {"role": "assistant", "content": "```json\n{\"risks\": ["}
]
```

This forces Claude to continue writing valid JSON starting with the risks array.

**Common mistakes:**
- Prefill is too long (constrains Claude too much)
- Prefill creates an invalid state (e.g., unclosed brackets Claude can't recover from)
- Using prefill when a clear instruction would suffice
- Forgetting that prefill is only available via the API, not the web UI

---

## 6. Be Specific and Direct

**When to use:** Always. Specificity improves every prompt.

**How:** State exactly what you want. Specify format, length, tone, audience, and constraints explicitly.

**Bad example:**
```
Summarize this article.
```

**Good example:**
```
Summarize this article in exactly 3 bullet points. Each bullet should be one sentence, written for a non-technical executive audience. Focus on business impact, not technical details.
```

**Common mistakes:**
- Assuming Claude will infer constraints ("make it short" is not specific)
- Conflicting instructions ("be concise" but "cover everything in detail")
- Not specifying the audience
- Leaving output format to chance

---

## 7. Use Stop Sequences

**When to use:** When you need to control where Claude stops generating, especially for structured outputs, tool use, or multi-turn workflows.

**How:** Set `stop_sequences` in the API request. Claude will stop generating when it produces that exact string.

**Example:**
```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    stop_sequences=["</answer>", "Human:"],
    messages=[{"role": "user", "content": "..."}]
)
```

Use cases:
- Stop after closing an XML tag: `["</answer>"]`
- Prevent Claude from simulating conversation turns: `["Human:", "User:"]`
- Extract just one section: stop after the first section tag closes

**Common mistakes:**
- Stop sequence is too common (triggers too early)
- Forgetting that stop sequences are case-sensitive and exact-match
- Not handling the case where Claude hits max_tokens instead of the stop sequence

---

## 8. Temperature and Top-p

**When to use:** When the default temperature doesn't match the task. Adjust based on whether you need creativity or consistency.

**Guidelines:**
| Task Type | Temperature | Top-p |
|-----------|-------------|-------|
| Code generation | 0.0 | 1.0 |
| Data extraction | 0.0 | 1.0 |
| Factual Q&A | 0.0 | 1.0 |
| Creative writing | 0.7-1.0 | 0.9 |
| Brainstorming | 0.8-1.0 | 0.95 |
| General chat | 0.3-0.5 | 1.0 |

**Example:**
```python
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=2048,
    temperature=0.0,  # Deterministic for code generation
    messages=[...]
)
```

**Common mistakes:**
- Setting temperature too high for factual/code tasks (introduces errors)
- Setting temperature to 0 for creative tasks (produces flat output)
- Adjusting both temperature and top-p simultaneously (usually only one is needed)

---

## 9. System Prompts

**When to use:** When building applications, chatbots, or any multi-turn interaction. Also useful for one-shot API calls where you need to set persistent context.

**How:** Use the `system` parameter in the API request. Structure the system prompt with clear sections.

**Example:**
```python
system_prompt = """You are a customer support agent for Acme Corp.

<rules>
1. Always be polite and professional
2. Never share internal pricing formulas
3. If you don't know the answer, say so and offer to escalate
4. Always confirm the customer's issue before proposing a solution
</rules>

<context>
Product: Acme Widget Pro
Current version: 3.2.1
Known issues: Battery drain on firmware 3.2.0 (fixed in 3.2.1)
</context>

<response_format>
1. Acknowledge the customer's concern
2. Ask clarifying questions if needed
3. Provide a solution or escalation path
4. Confirm the customer is satisfied
</response_format>"""
```

**Common mistakes:**
- System prompt is too long (>4000 tokens) without prompt caching
- Contradictory rules
- Including dynamic content that should be in the user message
- Not using XML tags to structure the system prompt
- Mixing instructions with examples without clear separation
