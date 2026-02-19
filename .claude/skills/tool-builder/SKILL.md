---
name: tool-builder
description: Creates properly formatted tool definitions for the Anthropic API with best-practice descriptions, JSON schemas, and tool_choice configuration. Use when user says "create tool definition", "build API tools", "define tools for Claude", "make a tool schema", or "tool definition".
argument-hint: "[tool-name or description]"
---

# Tool Builder

Build complete Anthropic API tool definitions with best-practice descriptions, validated JSON schemas, and correct tool_choice configuration.

## Workflow

### Step 1: Understand the Tool

- Parse `$ARGUMENTS` for tool name or description
- Ask the user what the tool should do, its parameters, and expected return values
- Determine if this is a single tool or a set of related tools (CRUD, search+detail, etc.)
- Clarify edge cases: What happens on invalid input? What are the limits?

### Step 2: Design the Schema

- Create a JSON Schema for `input_schema` following Anthropic best practices
- Use descriptive parameter names (`location_city` not `loc`)
- Add `enum` constraints for any finite set of options
- Use `format` for typed strings (`date-time`, `email`, `uri`)
- Use `minimum`/`maximum` for number constraints
- Clearly separate required vs optional parameters
- Add a `description` to every property
- Consult [references/tool-schemas.md](references/tool-schemas.md) for examples at each complexity level

### Step 3: Write Tool Definition

- Write a 3-4+ sentence `description` (this is critical for Claude's tool selection)
- Include parameter-level descriptions on every property
- Explain WHEN Claude should use this tool and WHEN NOT to
- Include example usage scenarios in the description text
- Consult [references/tool-best-practices.md](references/tool-best-practices.md)

### Step 4: Configure tool_choice (if needed)

Explain the options and recommend one:

| Type | Behavior | When to use |
|------|----------|-------------|
| `auto` | Claude decides when to use tools | Default; most flexible |
| `any` | Claude must use one of the provided tools | When every response needs a tool call |
| `tool` | Force a specific tool by name | When you always want one exact tool called |

- Discuss tradeoffs with the user
- Include `disable_parallel_tool_use` if ordering matters

### Step 5: Add Parallel Tool Use (if applicable)

- Consult [references/parallel-tools.md](references/parallel-tools.md)
- If tools are independent and stateless, recommend enabling parallel tool use
- If tools have sequential dependencies or hit rate-limited APIs, recommend disabling
- Configure the `tool_choice` object accordingly

### Step 6: Output

Deliver the following:

1. **Complete tool definition(s)** as JSON (ready to paste into an API call)
2. **Usage example** showing a full `messages` API call with the tool(s)
3. **Message flow** demonstrating the expected `tool_use` and `tool_result` exchange
4. **Configuration notes** on tool_choice and parallel settings chosen

Format output as copy-pasteable code blocks with language tags.
