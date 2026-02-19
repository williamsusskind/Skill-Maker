# Streaming Patterns

## Overview

Streaming uses Server-Sent Events (SSE) to deliver tokens as they are generated. Enable with `stream: true` in the request body. The endpoint is the same as non-streaming.

## Event Types

Events are sent in this order during a response:

```
message_start          -> Message object with metadata
content_block_start    -> Start of a content block (text, tool_use, thinking)
content_block_delta    -> Incremental content (repeated)
content_block_stop     -> End of current content block
message_delta          -> Final message metadata (stop_reason, usage)
message_stop           -> Stream complete
```

### message_start
```json
event: message_start
data: {
  "type": "message_start",
  "message": {
    "id": "msg_01ABC",
    "type": "message",
    "role": "assistant",
    "content": [],
    "model": "claude-sonnet-4-6",
    "usage": {"input_tokens": 25, "output_tokens": 1}
  }
}
```

### content_block_start
```json
event: content_block_start
data: {
  "type": "content_block_start",
  "index": 0,
  "content_block": {"type": "text", "text": ""}
}
```

For tool use:
```json
event: content_block_start
data: {
  "type": "content_block_start",
  "index": 1,
  "content_block": {"type": "tool_use", "id": "toolu_01ABC", "name": "get_weather", "input": {}}
}
```

For thinking:
```json
event: content_block_start
data: {
  "type": "content_block_start",
  "index": 0,
  "content_block": {"type": "thinking", "thinking": ""}
}
```

### content_block_delta

**Text delta:**
```json
event: content_block_delta
data: {
  "type": "content_block_delta",
  "index": 0,
  "delta": {"type": "text_delta", "text": "Hello"}
}
```

**Tool use delta (partial JSON):**
```json
event: content_block_delta
data: {
  "type": "content_block_delta",
  "index": 1,
  "delta": {"type": "input_json_delta", "partial_json": "{\"location\":"}
}
```

**Thinking delta:**
```json
event: content_block_delta
data: {
  "type": "content_block_delta",
  "index": 0,
  "delta": {"type": "thinking_delta", "thinking": "Let me analyze this step by step..."}
}
```

### content_block_stop
```json
event: content_block_stop
data: {"type": "content_block_stop", "index": 0}
```

### message_delta
```json
event: message_delta
data: {
  "type": "message_delta",
  "delta": {"stop_reason": "end_turn"},
  "usage": {"output_tokens": 150}
}
```

### message_stop
```json
event: message_stop
data: {"type": "message_stop"}
```

## Python SDK Streaming

### Using the stream manager (recommended):

```python
import anthropic

client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

# Access final message after stream completes
message = stream.get_final_message()
print(f"\nTokens used: {message.usage.input_tokens} in, {message.usage.output_tokens} out")
```

### Using raw events:

```python
import anthropic

client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
) as stream:
    for event in stream:
        if event.type == "content_block_delta":
            if event.delta.type == "text_delta":
                print(event.delta.text, end="", flush=True)
            elif event.delta.type == "input_json_delta":
                print(event.delta.partial_json, end="")
        elif event.type == "message_delta":
            print(f"\nStop reason: {event.delta.stop_reason}")
```

### Async streaming:

```python
import anthropic
import asyncio

async def main():
    client = anthropic.AsyncAnthropic()

    async with client.messages.stream(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello!"}],
    ) as stream:
        async for text in stream.text_stream:
            print(text, end="", flush=True)

asyncio.run(main())
```

## TypeScript SDK Streaming

### Using the stream manager:

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const stream = client.messages.stream({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello!" }],
});

stream.on("text", (text) => {
  process.stdout.write(text);
});

const message = await stream.finalMessage();
console.log(`\nTokens: ${message.usage.input_tokens} in, ${message.usage.output_tokens} out`);
```

### Using raw events:

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const stream = client.messages.stream({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello!" }],
});

for await (const event of stream) {
  if (
    event.type === "content_block_delta" &&
    event.delta.type === "text_delta"
  ) {
    process.stdout.write(event.delta.text);
  }
}
```

## Error Handling in Streams

### Connection drops
The stream may disconnect mid-response. Handle this by:
1. Catching connection errors
2. Storing accumulated text
3. Optionally retrying with the accumulated context

```python
import anthropic

client = anthropic.Anthropic()
accumulated_text = ""

try:
    with client.messages.stream(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Write a long essay..."}],
    ) as stream:
        for text in stream.text_stream:
            accumulated_text += text
            print(text, end="", flush=True)
except anthropic.APIConnectionError:
    print(f"\nConnection lost. Accumulated so far: {len(accumulated_text)} chars")
    # Optionally retry or save partial response
```

### Partial tool use responses
When streaming tool use, the JSON input arrives incrementally. Accumulate it before parsing:

```python
tool_input_json = ""

with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=messages,
) as stream:
    for event in stream:
        if event.type == "content_block_delta":
            if event.delta.type == "input_json_delta":
                tool_input_json += event.delta.partial_json
        elif event.type == "content_block_stop":
            if tool_input_json:
                import json
                tool_input = json.loads(tool_input_json)
                tool_input_json = ""  # Reset for next tool use block
```

## Token Counting from Stream Events

Token usage is split across two events:

1. **message_start**: Contains `input_tokens` in `message.usage`
2. **message_delta**: Contains `output_tokens` in `usage`

```python
input_tokens = 0
output_tokens = 0

with client.messages.stream(...) as stream:
    for event in stream:
        if event.type == "message_start":
            input_tokens = event.message.usage.input_tokens
        elif event.type == "message_delta":
            output_tokens = event.usage.output_tokens

print(f"Input: {input_tokens}, Output: {output_tokens}")
```
