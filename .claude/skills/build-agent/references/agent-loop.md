# The Agentic Tool-Use Loop

The core of any agentic system is the tool-use loop: send a message, check if the model wants to use tools, execute tools, return results, repeat until done.

---

## Python Implementation

```python
import anthropic
import json
from typing import Any

client = anthropic.Anthropic()
MODEL = "claude-sonnet-4-6"

# Define tools with JSON Schema
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather for a given location.",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "City and state/country, e.g. 'San Francisco, CA'"
                }
            },
            "required": ["location"]
        }
    },
    {
        "name": "search_database",
        "description": "Search a database for records matching a query.",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "Search query string"
                },
                "limit": {
                    "type": "integer",
                    "description": "Maximum number of results to return",
                    "default": 10
                }
            },
            "required": ["query"]
        }
    }
]


def execute_tool(tool_name: str, tool_input: dict) -> str:
    """Execute a tool and return the result as a string."""
    if tool_name == "get_weather":
        # Replace with actual API call
        return json.dumps({"temperature": 72, "condition": "sunny", "location": tool_input["location"]})
    elif tool_name == "search_database":
        # Replace with actual database query
        return json.dumps({"results": [], "query": tool_input["query"]})
    else:
        return json.dumps({"error": f"Unknown tool: {tool_name}"})


def extract_text(response) -> str:
    """Extract text content from a response."""
    text_parts = []
    for block in response.content:
        if hasattr(block, "text"):
            text_parts.append(block.text)
    return "\n".join(text_parts)


def run_agent(user_message: str, system_prompt: str = "", max_iterations: int = 10) -> str:
    """
    Run the agentic tool-use loop.

    Args:
        user_message: The user's input message
        system_prompt: Optional system prompt for the agent
        max_iterations: Maximum number of loop iterations (safety limit)

    Returns:
        The agent's final text response
    """
    messages = [{"role": "user", "content": user_message}]

    for iteration in range(max_iterations):
        # Make API call with tools
        response = client.messages.create(
            model=MODEL,
            max_tokens=4096,
            system=system_prompt,
            tools=tools,
            messages=messages
        )

        # Log iteration info
        print(f"[Iteration {iteration + 1}] stop_reason={response.stop_reason}, "
              f"tokens: in={response.usage.input_tokens}, out={response.usage.output_tokens}")

        # Check if Claude is done (no more tool calls)
        if response.stop_reason == "end_turn":
            return extract_text(response)

        # Process tool calls
        if response.stop_reason == "tool_use":
            tool_results = []

            for block in response.content:
                if block.type == "tool_use":
                    print(f"  Tool call: {block.name}({json.dumps(block.input)})")

                    # Execute the tool
                    try:
                        result = execute_tool(block.name, block.input)
                    except Exception as e:
                        result = json.dumps({"error": str(e)})

                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result
                    })

            # CRITICAL: Append the assistant's response (including tool_use blocks)
            messages.append({"role": "assistant", "content": response.content})

            # CRITICAL: Append tool results as a user message
            messages.append({"role": "user", "content": tool_results})
        else:
            # Unexpected stop reason
            print(f"  Unexpected stop_reason: {response.stop_reason}")
            return extract_text(response)

    return f"Agent reached maximum iterations ({max_iterations}). Last response may be incomplete."


# Usage
if __name__ == "__main__":
    result = run_agent(
        user_message="What's the weather in San Francisco and New York?",
        system_prompt="You are a helpful assistant with access to weather data."
    )
    print(f"\nFinal result:\n{result}")
```

---

## TypeScript Implementation

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const MODEL = "claude-sonnet-4-6";

const tools: Anthropic.Messages.Tool[] = [
  {
    name: "get_weather",
    description: "Get current weather for a given location.",
    input_schema: {
      type: "object" as const,
      properties: {
        location: {
          type: "string",
          description: "City and state/country",
        },
      },
      required: ["location"],
    },
  },
];

function executeTool(name: string, input: Record<string, unknown>): string {
  if (name === "get_weather") {
    return JSON.stringify({ temperature: 72, condition: "sunny", location: input.location });
  }
  return JSON.stringify({ error: `Unknown tool: ${name}` });
}

function extractText(response: Anthropic.Messages.Message): string {
  return response.content
    .filter((block): block is Anthropic.Messages.TextBlock => block.type === "text")
    .map((block) => block.text)
    .join("\n");
}

async function runAgent(
  userMessage: string,
  systemPrompt: string = "",
  maxIterations: number = 10
): Promise<string> {
  const messages: Anthropic.Messages.MessageParam[] = [
    { role: "user", content: userMessage },
  ];

  for (let i = 0; i < maxIterations; i++) {
    const response = await client.messages.create({
      model: MODEL,
      max_tokens: 4096,
      system: systemPrompt,
      tools,
      messages,
    });

    console.log(
      `[Iteration ${i + 1}] stop_reason=${response.stop_reason}, ` +
      `tokens: in=${response.usage.input_tokens}, out=${response.usage.output_tokens}`
    );

    if (response.stop_reason === "end_turn") {
      return extractText(response);
    }

    if (response.stop_reason === "tool_use") {
      const toolResults: Anthropic.Messages.ToolResultBlockParam[] = [];

      for (const block of response.content) {
        if (block.type === "tool_use") {
          console.log(`  Tool call: ${block.name}(${JSON.stringify(block.input)})`);
          const result = executeTool(block.name, block.input as Record<string, unknown>);
          toolResults.push({
            type: "tool_result",
            tool_use_id: block.id,
            content: result,
          });
        }
      }

      messages.push({ role: "assistant", content: response.content });
      messages.push({ role: "user", content: toolResults });
    }
  }

  return `Agent reached maximum iterations (${maxIterations}).`;
}

// Usage
runAgent(
  "What's the weather in San Francisco?",
  "You are a helpful assistant."
).then(console.log);
```

---

## Key Concepts

### Message Flow

The conversation history for a tool-using agent looks like this:

```
1. user: "What's the weather in SF?"
2. assistant: [TextBlock("Let me check..."), ToolUseBlock(name="get_weather", input={"location":"SF"})]
3. user: [ToolResultBlock(tool_use_id="toolu_xxx", content='{"temp": 72}')]
4. assistant: [TextBlock("The weather in SF is 72F and sunny.")]
```

### Stop Reasons

- `"end_turn"`: Claude is done speaking and not requesting any tools. Extract the text response.
- `"tool_use"`: Claude wants to use one or more tools. Process all tool_use blocks and return results.
- `"max_tokens"`: Response was truncated due to max_tokens limit. Consider increasing max_tokens.
- `"stop_sequence"`: A custom stop sequence was hit.

### Multiple Tool Calls

Claude can request multiple tools in a single response. Always process ALL tool_use blocks and return ALL results:

```python
# Claude might return content like:
# [TextBlock("Let me check both..."), ToolUseBlock(get_weather, SF), ToolUseBlock(get_weather, NY)]
# You must return results for BOTH tool calls
```

### Error Handling in Tool Results

If a tool fails, return the error as the tool result (do not raise an exception):

```python
tool_results.append({
    "type": "tool_result",
    "tool_use_id": block.id,
    "content": json.dumps({"error": "Database connection failed"}),
    "is_error": True  # Optional: signals to Claude this was an error
})
```

### Token Tracking

Track tokens across iterations to monitor cost:

```python
total_input_tokens = 0
total_output_tokens = 0

for iteration in range(max_iterations):
    response = client.messages.create(...)
    total_input_tokens += response.usage.input_tokens
    total_output_tokens += response.usage.output_tokens

    # Check budget
    if total_input_tokens + total_output_tokens > MAX_TOTAL_TOKENS:
        print("Token budget exceeded")
        break
```
