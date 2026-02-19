# Metaprompt Template

A metaprompt is a prompt that generates other prompts. Use this when the user says "metaprompt" or needs a reusable prompt generator.

## When to Use Metaprompt vs Manual Crafting

**Use metaprompt when:**
- You need to generate many prompts for similar task types
- The user wants a reusable prompt template they can apply to different tasks
- The task description is well-defined but the prompt approach is not
- You want to standardize prompt quality across a team

**Use manual crafting when:**
- The task is unique and won't be repeated
- The prompt requires deep domain expertise and nuance
- The user already has a specific structure in mind
- The task is simple enough that a metaprompt adds unnecessary complexity

## The Metaprompt Template

Use the following template when the user requests a metaprompt. Fill in the placeholders based on the user's task description.

```
You are an expert prompt engineer. Your task is to create an optimized prompt
for the following task. Apply Anthropic's best practices systematically.

<task_description>
{{TASK_DESCRIPTION}}
</task_description>

<target_audience>
{{TARGET_AUDIENCE - who will use the generated prompt}}
</target_audience>

<expected_output>
{{EXPECTED_OUTPUT_FORMAT - what the final prompt should produce}}
</expected_output>

Follow this process to generate the prompt:

<step_1>
ANALYZE THE TASK
- What type of task is this? (classification, generation, extraction, analysis, transformation, conversation)
- What level of reasoning is required? (simple lookup, moderate analysis, complex multi-step reasoning)
- Is the output format well-defined or open-ended?
- What are the potential edge cases?
- What could go wrong with a naive prompt?
</step_1>

<step_2>
SELECT TECHNIQUES
Based on your analysis, select which techniques to apply:

- Role: Choose an appropriate expert persona
  Apply if: Always (every prompt benefits from a role)

- XML Structure: Design the tag structure
  Apply if: The prompt has 3+ sections or needs structured I/O

- Chain of Thought: Add reasoning steps
  Apply if: Task requires analysis, comparison, or multi-step logic

- Few-Shot Examples: Create 2-3 demonstrations
  Apply if: Output format is specific or task is ambiguous

- Prefilling: Start the assistant response
  Apply if: Output must be in a specific format (JSON, code, etc.)

- Specificity: Eliminate all ambiguity
  Apply if: Always

- Stop Sequences: Control output boundaries
  Apply if: Need to extract just one section or prevent over-generation

- Temperature: Set creativity level
  Apply if: Task is clearly creative (high) or deterministic (low)

- System Prompt: Separate persistent context
  Apply if: Building a multi-turn application or chatbot
</step_2>

<step_3>
GENERATE THE PROMPT
Write the complete prompt incorporating all selected techniques.
Structure it with XML tags if applicable.
Include few-shot examples if applicable.
Add prefilling if applicable.
</step_3>

<step_4>
VALIDATE THE PROMPT
Review the generated prompt against this checklist:
- Is the role clear and relevant?
- Are instructions specific and unambiguous?
- Is user input separated from instructions?
- Are examples representative of the task?
- Would this prompt handle edge cases gracefully?
- Is it token-efficient (no redundancy)?
- Are there any contradictory instructions?
</step_4>

<output_format>
Present the generated prompt in a code block.
Then provide:
1. Recommended API parameters (model, temperature, max_tokens)
2. Explanation of technique choices
3. Known limitations or edge cases
4. Suggestions for customization
</output_format>
```

## Customization Variables

When presenting the metaprompt to the user, explain these customization points:

| Variable | Description | Example |
|----------|-------------|---------|
| `TASK_DESCRIPTION` | What the generated prompt should accomplish | "Classify customer support tickets by urgency and category" |
| `TARGET_AUDIENCE` | Who will use the generated prompt | "Support team using the API", "Developers integrating Claude" |
| `EXPECTED_OUTPUT_FORMAT` | What the final prompt produces | "JSON with urgency and category fields", "Markdown report" |

## Example: Using the Metaprompt

**User input:** "I need a metaprompt for generating code review prompts"

**How to apply:**
1. Set TASK_DESCRIPTION to "Review code for bugs, security issues, and best practices"
2. Set TARGET_AUDIENCE to "Development teams reviewing pull requests"
3. Set EXPECTED_OUTPUT_FORMAT to "Structured review with severity ratings and specific line references"
4. Run the metaprompt template with these values filled in
5. The output will be a complete, optimized code review prompt

## Advanced: Recursive Metaprompt

For users who want maximum flexibility, the metaprompt can be made recursive -- it generates a metaprompt that generates prompts. This is rarely needed but useful for:
- Building prompt libraries for organizations
- Creating prompt generation APIs
- Training teams on prompt engineering

To make it recursive, wrap the template above in another layer:
```
Generate a metaprompt that, when given a task type from the following
categories, produces an optimized prompt for that task:

Categories: {{LIST_OF_TASK_CATEGORIES}}

The metaprompt should apply the right techniques automatically based
on the task category.
```
