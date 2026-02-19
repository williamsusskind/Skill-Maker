# Agentic Architecture Patterns

Five proven patterns for building agentic AI systems. Each pattern addresses a different class of problems.

---

## 1. Prompt Chaining

**What it is:** A chain of LLM calls where each step's output feeds the next step's input, with optional validation gates between steps.

**When to use:**
- Tasks that decompose into fixed, sequential steps
- Each step transforms or enriches the data
- You need validation/quality gates between steps
- Example: Extract data -> Validate -> Transform -> Load

**Architecture:**

```
[Input] -> [Step 1: Extract] -> [Gate: Valid?] -> [Step 2: Transform] -> [Gate: Valid?] -> [Step 3: Load] -> [Output]
                                      |                                        |
                                      v                                        v
                                 [Abort/Retry]                            [Abort/Retry]
```

**Key design decisions:**
- Gate pattern: Validate output between steps, abort early on failure
- Each step should have a focused system prompt
- Steps can use different models (cheap for simple steps, powerful for complex)
- Pass only necessary context between steps (not entire conversation)

**Python code skeleton:**

```python
import anthropic

client = anthropic.Anthropic()

def chain_step(system_prompt: str, user_input: str, model: str = "claude-sonnet-4-6") -> str:
    """Execute a single step in the chain."""
    response = client.messages.create(
        model=model,
        max_tokens=4096,
        system=system_prompt,
        messages=[{"role": "user", "content": user_input}]
    )
    return response.content[0].text

def validate_gate(output: str, criteria: str) -> bool:
    """Validate output meets criteria before passing to next step."""
    result = chain_step(
        system_prompt="You are a validator. Check if the output meets the criteria. Reply PASS or FAIL with a brief reason.",
        user_input=f"Criteria: {criteria}\n\nOutput to validate:\n{output}",
        model="claude-haiku-4-5"  # Use cheaper model for validation
    )
    return "PASS" in result.upper()

def run_chain(input_data: str) -> str:
    # Step 1: Extract
    extracted = chain_step(
        system_prompt="Extract structured data from the input. Return JSON.",
        user_input=input_data
    )
    if not validate_gate(extracted, "Output must be valid JSON with required fields"):
        return "FAILED at extraction step"

    # Step 2: Transform
    transformed = chain_step(
        system_prompt="Transform the extracted data into the target format.",
        user_input=f"Transform this data:\n{extracted}"
    )
    if not validate_gate(transformed, "Output must match target schema"):
        return "FAILED at transformation step"

    # Step 3: Load
    final = chain_step(
        system_prompt="Generate the final output from the transformed data.",
        user_input=f"Generate final output:\n{transformed}"
    )
    return final
```

---

## 2. Routing

**What it is:** Classify the input first, then route to a specialized handler based on the classification.

**When to use:**
- Different input types need fundamentally different processing
- You want specialized system prompts per category
- Complexity varies by input type (simple vs. complex handlers)
- Example: Customer support routing (billing/technical/general)

**Architecture:**

```
                         +-> [Handler A: Billing] -----+
                         |                              |
[Input] -> [Classifier] -+-> [Handler B: Technical] ---+-> [Output]
                         |                              |
                         +-> [Handler C: General] -----+
```

**Key design decisions:**
- Classifier should be fast and cheap (use haiku)
- Handlers can be different models, prompts, or even different tools
- Include a fallback/default handler
- Classification prompt should output a structured category label

**Python code skeleton:**

```python
import anthropic

client = anthropic.Anthropic()

# Handler configurations
HANDLERS = {
    "billing": {
        "system_prompt": "You are a billing specialist. Help with invoices, payments, and subscription issues.",
        "model": "claude-sonnet-4-6"
    },
    "technical": {
        "system_prompt": "You are a technical support engineer. Help with bugs, setup, and troubleshooting.",
        "model": "claude-sonnet-4-6"
    },
    "general": {
        "system_prompt": "You are a helpful customer service agent. Handle general inquiries.",
        "model": "claude-haiku-4-5"
    }
}

def classify(user_input: str) -> str:
    """Classify input into a routing category."""
    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=50,
        system="Classify the user's request into exactly one category: billing, technical, or general. Reply with just the category name.",
        messages=[{"role": "user", "content": user_input}]
    )
    category = response.content[0].text.strip().lower()
    return category if category in HANDLERS else "general"

def route_and_handle(user_input: str) -> str:
    """Classify input and route to appropriate handler."""
    category = classify(user_input)
    handler = HANDLERS[category]

    response = client.messages.create(
        model=handler["model"],
        max_tokens=4096,
        system=handler["system_prompt"],
        messages=[{"role": "user", "content": user_input}]
    )
    return response.content[0].text
```

---

## 3. Orchestrator-Workers

**What it is:** A central LLM (orchestrator) dynamically breaks down a complex task, delegates subtasks to worker LLMs, collects results, and synthesizes a final answer.

**When to use:**
- Complex tasks where subtasks are not predictable in advance
- The orchestrator needs to decide what to do based on intermediate results
- Multiple specialized capabilities are needed
- Example: Coding agent that plans edits, delegates file changes to workers

**Architecture:**

```
[Input] -> [Orchestrator: Plan] -> [Worker 1: Subtask A] -> [Orchestrator: Collect]
                |                  [Worker 2: Subtask B] ->        |
                |                  [Worker 3: Subtask C] ->        |
                v                                                  v
          [Orchestrator: Revise plan if needed]            [Orchestrator: Synthesize] -> [Output]
```

**Key design decisions:**
- Orchestrator uses a powerful model (opus/sonnet) for planning
- Workers can use cheaper models for focused subtasks
- Orchestrator should output structured plans (JSON with subtask list)
- Include a "done" check so orchestrator knows when to stop delegating

**Python code skeleton:**

```python
import anthropic
import json

client = anthropic.Anthropic()

def orchestrate(task: str, max_rounds: int = 5) -> str:
    """Orchestrator that plans and delegates to workers."""
    context = {"task": task, "completed_subtasks": [], "results": []}

    for round_num in range(max_rounds):
        # Orchestrator: Plan next steps
        plan_response = client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=4096,
            system="""You are an orchestrator. Given a task and completed work so far,
            decide what subtasks to delegate next. Return JSON:
            {"subtasks": [{"id": "1", "description": "...", "type": "research|write|analyze"}], "done": false}
            Set "done": true when the task is complete.""",
            messages=[{"role": "user", "content": json.dumps(context)}]
        )
        plan = json.loads(plan_response.content[0].text)

        if plan.get("done", False):
            break

        # Delegate to workers
        for subtask in plan["subtasks"]:
            result = run_worker(subtask)
            context["completed_subtasks"].append(subtask["id"])
            context["results"].append({"subtask_id": subtask["id"], "result": result})

    # Final synthesis
    synthesis = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        system="Synthesize all worker results into a final, coherent output.",
        messages=[{"role": "user", "content": json.dumps(context)}]
    )
    return synthesis.content[0].text

def run_worker(subtask: dict) -> str:
    """Execute a single subtask with a focused worker."""
    worker_prompts = {
        "research": "You are a research assistant. Provide thorough, factual information.",
        "write": "You are a technical writer. Write clear, well-structured content.",
        "analyze": "You are an analyst. Provide detailed analysis with evidence."
    }
    system = worker_prompts.get(subtask["type"], "Complete the assigned subtask thoroughly.")

    response = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=4096,
        system=system,
        messages=[{"role": "user", "content": subtask["description"]}]
    )
    return response.content[0].text
```

---

## 4. Evaluator-Optimizer

**What it is:** One LLM generates output, another evaluates it against criteria, and the loop continues until quality threshold is met or max iterations reached.

**When to use:**
- Clear, measurable evaluation criteria exist
- Iterative refinement demonstrably improves output quality
- Quality is more important than speed/cost
- Example: Code generation with automated test evaluation

**Architecture:**

```
[Input] -> [Generator] -> [Output v1] -> [Evaluator] -> Pass? -> [Final Output]
                ^                              |
                |                              | Fail
                +--- [Feedback + Output v1] <--+
```

**Key design decisions:**
- Generator should receive specific feedback, not just "try again"
- Evaluator should use a rubric with clear pass/fail criteria
- Set maximum iterations (3-5 typically sufficient)
- Track quality scores to detect improvement plateau
- Consider using a stronger model for evaluation than generation

**Python code skeleton:**

```python
import anthropic

client = anthropic.Anthropic()

def generate(task: str, feedback: str = "", previous_output: str = "") -> str:
    """Generate or regenerate output based on feedback."""
    if feedback:
        prompt = f"Task: {task}\n\nPrevious attempt:\n{previous_output}\n\nFeedback:\n{feedback}\n\nGenerate an improved version."
    else:
        prompt = f"Task: {task}"

    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        system="You are an expert. Generate high-quality output for the given task.",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.content[0].text

def evaluate(task: str, output: str, criteria: str) -> dict:
    """Evaluate output against criteria. Returns score and feedback."""
    response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=2048,
        system="""Evaluate the output against the criteria. Return JSON:
        {"score": 1-5, "passed": true/false, "feedback": "specific improvement suggestions"}
        Score 4+ means passed.""",
        messages=[{"role": "user", "content": f"Task: {task}\nCriteria: {criteria}\nOutput:\n{output}"}]
    )
    import json
    return json.loads(response.content[0].text)

def eval_optimize_loop(task: str, criteria: str, max_iterations: int = 5) -> str:
    """Generate-evaluate loop until quality threshold met."""
    output = generate(task)

    for i in range(max_iterations):
        evaluation = evaluate(task, output, criteria)
        print(f"Iteration {i+1}: Score {evaluation['score']}/5")

        if evaluation["passed"]:
            return output

        output = generate(task, feedback=evaluation["feedback"], previous_output=output)

    return output  # Return best effort after max iterations
```

---

## 5. Parallelization

**What it is:** Split a task into independent subtasks, process them concurrently, then merge results. Two variants: sectioning (different aspects) and voting (same task, aggregate).

**When to use:**
- Subtasks are genuinely independent (no data dependencies)
- Latency is a concern and concurrent processing helps
- For voting: you want higher confidence through redundancy
- Example: Analyze a document from 5 different perspectives simultaneously

**Architecture (Sectioning):**

```
              +-> [Worker 1: Aspect A] --+
              |                          |
[Input] -> [Split] -> [Worker 2: Aspect B] --+-> [Merge] -> [Output]
              |                          |
              +-> [Worker 3: Aspect C] --+
```

**Architecture (Voting):**

```
              +-> [Worker 1: Full task] --+
              |                           |
[Input] -> [Fan-out] -> [Worker 2: Full task] --+-> [Aggregate] -> [Output]
              |                           |
              +-> [Worker 3: Full task] --+
```

**Key design decisions:**
- Ensure subtasks are truly independent (no shared state)
- Use asyncio (Python) or Promise.all (TypeScript) for concurrency
- Merge strategy depends on task: concatenate, vote, synthesize
- Voting works well for classification tasks (majority wins)

**Python code skeleton (Sectioning):**

```python
import anthropic
import asyncio

async_client = anthropic.AsyncAnthropic()

async def process_aspect(aspect: str, input_data: str) -> dict:
    """Process one aspect of the input concurrently."""
    response = await async_client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        system=f"Analyze the following from the perspective of: {aspect}",
        messages=[{"role": "user", "content": input_data}]
    )
    return {"aspect": aspect, "result": response.content[0].text}

async def parallel_section(input_data: str, aspects: list[str]) -> str:
    """Process multiple aspects in parallel, then merge."""
    tasks = [process_aspect(aspect, input_data) for aspect in aspects]
    results = await asyncio.gather(*tasks)

    # Merge results
    merge_input = "\n\n".join(
        f"## {r['aspect']}\n{r['result']}" for r in results
    )
    merge_response = await async_client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=4096,
        system="Synthesize these parallel analyses into a coherent summary.",
        messages=[{"role": "user", "content": merge_input}]
    )
    return merge_response.content[0].text

# Usage
async def main():
    result = await parallel_section(
        input_data="[document to analyze]",
        aspects=["technical accuracy", "writing quality", "business impact"]
    )
    print(result)

asyncio.run(main())
```

**Python code skeleton (Voting):**

```python
import asyncio
from collections import Counter

async def vote_classify(input_data: str, num_voters: int = 3) -> str:
    """Run classification multiple times and take majority vote."""
    async def single_vote():
        response = await async_client.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=50,
            system="Classify the input into exactly one category: positive, negative, or neutral. Reply with just the category.",
            messages=[{"role": "user", "content": input_data}]
        )
        return response.content[0].text.strip().lower()

    votes = await asyncio.gather(*[single_vote() for _ in range(num_voters)])
    winner = Counter(votes).most_common(1)[0][0]
    return winner
```

**TypeScript code skeleton (Parallelization):**

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function processAspect(aspect: string, input: string) {
  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 4096,
    system: `Analyze from the perspective of: ${aspect}`,
    messages: [{ role: "user", content: input }],
  });
  return { aspect, result: response.content[0].type === "text" ? response.content[0].text : "" };
}

async function parallelAnalysis(input: string, aspects: string[]) {
  const results = await Promise.all(
    aspects.map((aspect) => processAspect(aspect, input))
  );
  // Merge results...
  return results;
}
```
