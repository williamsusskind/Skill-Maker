---
name: build-agent
description: Scaffolds agentic AI architectures using five documented patterns - prompt chaining, routing, orchestrator-workers, evaluator-optimizer, and parallelization. Generates production-ready agent code with tool-use loops, cost controls, and observability. Use when user says "build an agent", "create agent architecture", "scaffold agentic workflow", or "agent pattern".
argument-hint: "[pattern or use-case]"
---

# Build Agent

Scaffold production-ready agentic AI systems using proven architectural patterns.

## Step 1: Identify Pattern

Parse `$ARGUMENTS` to determine which pattern the user needs.

If a specific pattern is named (chaining, routing, orchestrator, evaluator, parallelization), use it directly. Otherwise, ask the user about their use case and recommend based on this table:

| Use Case | Recommended Pattern |
|----------|-------------------|
| Pipeline with validation gates between steps | **Prompt Chaining** |
| Different handlers for different input types | **Routing** |
| Complex task with unpredictable subtasks | **Orchestrator-Workers** |
| Output quality improvement through iteration | **Evaluator-Optimizer** |
| Independent tasks that benefit from concurrency | **Parallelization** |

Consult `references/agent-patterns.md` for detailed architecture descriptions, when-to-use guidance, and code skeletons for all 5 patterns.

## Step 2: Choose Language

Ask the user which language they prefer:

- **Python** (recommended): Uses `anthropic` SDK with `asyncio` for concurrency. Best ecosystem support for AI tooling.
- **TypeScript**: Uses `@anthropic-ai/sdk` with native `async/await`. Good for Node.js backends and full-stack projects.

Default to Python if the user has no preference.

## Step 3: Build Core Loop

Implement the agentic tool-use loop following `references/agent-loop.md`:

1. Define tool schemas with names, descriptions, and input_schema
2. Send initial user message to Claude with tools available
3. Check `stop_reason` on each response:
   - `"end_turn"` -> Extract final text and return
   - `"tool_use"` -> Execute requested tools, return results, continue loop
4. Append assistant message and tool results to conversation history
5. Loop until end_turn or max iterations reached

Key implementation details:
- Tool results must include `tool_use_id` matching the request
- Messages alternate: user -> assistant (tool_use) -> user (tool_result) -> ...
- Always set `max_iterations` to prevent infinite loops

## Step 4: Add Production Safeguards

Consult `references/agent-production.md` and add these safeguards to every generated agent:

- **Max iteration limit**: Default 10-50 depending on task complexity
- **Token/cost budget tracking**: Track cumulative input_tokens and output_tokens per iteration
- **Timeout handling**: Per-request timeout (60s) and total agent timeout (5-30 min)
- **Human-in-the-loop checkpoints**: For high-stakes actions (file writes, API calls, financial transactions), pause and confirm
- **Structured logging**: JSON logs for every LLM call and tool execution with timestamps, token counts, and latencies
- **Error recovery**: Retry transient errors (429, 500, 529) with exponential backoff; fail fast on permanent errors (400, 401)

## Step 5: Generate Code

Write the complete, runnable agent to the user's project:

1. **Main agent file**: Complete implementation with chosen pattern
2. **Tool definitions**: Example tools relevant to the use case (at least 2-3)
3. **Configuration**: Environment variables, model selection, budget limits
4. **Error handling**: Try/except blocks with retry logic for API errors
5. **Usage example**: Show how to invoke the agent with sample input
6. **Test instructions**: How to run the agent and verify it works

### Output Checklist

Before delivering the agent code, verify:

- [ ] Tool-use loop correctly handles both `end_turn` and `tool_use` stop reasons
- [ ] Max iterations limit is set and enforced
- [ ] Token usage is tracked per iteration
- [ ] All tool results include correct `tool_use_id`
- [ ] Error handling covers network errors, API errors, and tool execution failures
- [ ] Code runs without modification (all imports, all dependencies listed)
- [ ] Human-in-the-loop is implemented for any destructive or high-stakes tools
