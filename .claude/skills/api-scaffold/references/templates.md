# Code Templates

Complete, runnable code templates for each language and feature.

---

## Python Templates

### Basic Message (Sync)

```python
import anthropic
import os

client = anthropic.Anthropic(
    api_key=os.environ.get("ANTHROPIC_API_KEY"),
)

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "What is the capital of France?"}
    ],
)

print(message.content[0].text)
print(f"Tokens: {message.usage.input_tokens} in, {message.usage.output_tokens} out")
```

### Basic Message (Async)

```python
import anthropic
import asyncio

async def main():
    client = anthropic.AsyncAnthropic()

    message = await client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        messages=[
            {"role": "user", "content": "What is the capital of France?"}
        ],
    )

    print(message.content[0].text)

asyncio.run(main())
```

### Streaming Message

```python
import anthropic

client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Tell me a short story."}
    ],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

print()  # Newline after stream
message = stream.get_final_message()
print(f"Tokens: {message.usage.input_tokens} in, {message.usage.output_tokens} out")
```

### Tool Use

```python
import anthropic
import json

client = anthropic.Anthropic()

# Define tools
tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a location.",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "City and state, e.g. San Francisco, CA",
                },
                "unit": {
                    "type": "string",
                    "enum": ["celsius", "fahrenheit"],
                    "description": "Temperature unit (default: fahrenheit)",
                },
            },
            "required": ["location"],
        },
    }
]

messages = [{"role": "user", "content": "What's the weather in San Francisco?"}]

# First API call - Claude decides to use the tool
response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=messages,
)

# Check if Claude wants to use a tool
if response.stop_reason == "tool_use":
    # Find the tool use block
    tool_use = next(block for block in response.content if block.type == "tool_use")
    tool_name = tool_use.name
    tool_input = tool_use.input

    print(f"Claude wants to call: {tool_name}({json.dumps(tool_input)})")

    # Execute the tool (replace with your actual implementation)
    tool_result = "72°F, sunny, humidity 45%"

    # Send tool result back to Claude
    messages.append({"role": "assistant", "content": response.content})
    messages.append({
        "role": "user",
        "content": [
            {
                "type": "tool_result",
                "tool_use_id": tool_use.id,
                "content": tool_result,
            }
        ],
    })

    # Second API call - Claude incorporates the tool result
    final_response = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=1024,
        tools=tools,
        messages=messages,
    )

    print(final_response.content[0].text)
```

### Vision (Base64)

```python
import anthropic
import base64
from pathlib import Path

client = anthropic.Anthropic()

# Read and encode the image
image_path = Path("image.jpg")
image_data = base64.standard_b64encode(image_path.read_bytes()).decode("utf-8")

# Determine media type from extension
media_types = {".jpg": "image/jpeg", ".jpeg": "image/jpeg", ".png": "image/png",
               ".gif": "image/gif", ".webp": "image/webp"}
media_type = media_types.get(image_path.suffix.lower(), "image/jpeg")

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": media_type,
                        "data": image_data,
                    },
                },
                {
                    "type": "text",
                    "text": "Describe what you see in this image.",
                },
            ],
        }
    ],
)

print(message.content[0].text)
```

### Vision (URL)

```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "url",
                        "url": "https://example.com/image.jpg",
                    },
                },
                {
                    "type": "text",
                    "text": "Describe what you see in this image.",
                },
            ],
        }
    ],
)

print(message.content[0].text)
```

### Prompt Caching

```python
import anthropic

client = anthropic.Anthropic()

# Large system prompt that benefits from caching
long_context = "..." * 1000  # Your large reference document

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": f"You are a helpful assistant. Here is the reference material:\n\n{long_context}",
            "cache_control": {"type": "ephemeral"},  # Cache this block
        }
    ],
    messages=[
        {"role": "user", "content": "Summarize the key points from the reference material."}
    ],
)

print(message.content[0].text)
print(f"Cache creation tokens: {message.usage.cache_creation_input_tokens}")
print(f"Cache read tokens: {message.usage.cache_read_input_tokens}")
print(f"Input tokens (uncached): {message.usage.input_tokens}")
```

### Extended Thinking

```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    temperature=1.0,  # Required for extended thinking
    thinking={
        "type": "enabled",
        "budget_tokens": 10000,  # Max tokens for thinking (min 1024)
    },
    messages=[
        {"role": "user", "content": "What is the optimal strategy for the Monty Hall problem? Prove it mathematically."}
    ],
)

# Process response - thinking blocks come first, then text
for block in message.content:
    if block.type == "thinking":
        print("=== THINKING ===")
        print(block.thinking)
        print("=== END THINKING ===\n")
    elif block.type == "text":
        print("=== ANSWER ===")
        print(block.text)

print(f"\nTokens: {message.usage.input_tokens} in, {message.usage.output_tokens} out")
```

### Error Handling with Retry

```python
import anthropic
import time

client = anthropic.Anthropic()

def create_message_with_retry(max_retries=3, **kwargs):
    """Send a message with exponential backoff retry."""
    for attempt in range(max_retries):
        try:
            return client.messages.create(**kwargs)
        except anthropic.RateLimitError as e:
            if attempt == max_retries - 1:
                raise
            wait = 2 ** attempt  # 1s, 2s, 4s
            print(f"Rate limited. Waiting {wait}s...")
            time.sleep(wait)
        except anthropic.APIStatusError as e:
            if e.status_code in (500, 529) and attempt < max_retries - 1:
                wait = 2 ** attempt
                print(f"Server error {e.status_code}. Waiting {wait}s...")
                time.sleep(wait)
            else:
                raise

# Usage
message = create_message_with_retry(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(message.content[0].text)
```

---

## TypeScript Templates

### Basic Message

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function main() {
  const message = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "What is the capital of France?" }],
  });

  if (message.content[0].type === "text") {
    console.log(message.content[0].text);
  }
  console.log(
    `Tokens: ${message.usage.input_tokens} in, ${message.usage.output_tokens} out`
  );
}

main();
```

### Streaming Message

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function main() {
  const stream = client.messages.stream({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    messages: [{ role: "user", content: "Tell me a short story." }],
  });

  stream.on("text", (text) => {
    process.stdout.write(text);
  });

  const message = await stream.finalMessage();
  console.log(
    `\nTokens: ${message.usage.input_tokens} in, ${message.usage.output_tokens} out`
  );
}

main();
```

### Tool Use

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const tools: Anthropic.Messages.Tool[] = [
  {
    name: "get_weather",
    description: "Get the current weather for a location.",
    input_schema: {
      type: "object" as const,
      properties: {
        location: {
          type: "string",
          description: "City and state, e.g. San Francisco, CA",
        },
        unit: {
          type: "string",
          enum: ["celsius", "fahrenheit"],
          description: "Temperature unit",
        },
      },
      required: ["location"],
    },
  },
];

async function main() {
  const messages: Anthropic.Messages.MessageParam[] = [
    { role: "user", content: "What's the weather in San Francisco?" },
  ];

  const response = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    tools,
    messages,
  });

  if (response.stop_reason === "tool_use") {
    const toolUse = response.content.find(
      (block): block is Anthropic.Messages.ToolUseBlock =>
        block.type === "tool_use"
    );

    if (toolUse) {
      console.log(`Tool call: ${toolUse.name}(${JSON.stringify(toolUse.input)})`);

      // Execute tool and send result back
      const toolResult = "72°F, sunny, humidity 45%";

      messages.push({ role: "assistant", content: response.content });
      messages.push({
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: toolUse.id,
            content: toolResult,
          },
        ],
      });

      const finalResponse = await client.messages.create({
        model: "claude-sonnet-4-6",
        max_tokens: 1024,
        tools,
        messages,
      });

      if (finalResponse.content[0].type === "text") {
        console.log(finalResponse.content[0].text);
      }
    }
  }
}

main();
```

### Vision

```typescript
import Anthropic from "@anthropic-ai/sdk";
import * as fs from "fs";
import * as path from "path";

const client = new Anthropic();

async function main() {
  const imagePath = "image.jpg";
  const imageData = fs.readFileSync(imagePath);
  const base64Data = imageData.toString("base64");

  const ext = path.extname(imagePath).toLowerCase();
  const mediaTypes: Record<string, Anthropic.Messages.Base64ImageSource["media_type"]> = {
    ".jpg": "image/jpeg",
    ".jpeg": "image/jpeg",
    ".png": "image/png",
    ".gif": "image/gif",
    ".webp": "image/webp",
  };

  const message = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    messages: [
      {
        role: "user",
        content: [
          {
            type: "image",
            source: {
              type: "base64",
              media_type: mediaTypes[ext] || "image/jpeg",
              data: base64Data,
            },
          },
          {
            type: "text",
            text: "Describe what you see in this image.",
          },
        ],
      },
    ],
  });

  if (message.content[0].type === "text") {
    console.log(message.content[0].text);
  }
}

main();
```

### Prompt Caching

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function main() {
  const longContext = "...".repeat(1000); // Your large reference document

  const message = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 1024,
    system: [
      {
        type: "text",
        text: `You are a helpful assistant. Reference:\n\n${longContext}`,
        cache_control: { type: "ephemeral" },
      },
    ],
    messages: [
      { role: "user", content: "Summarize the key points." },
    ],
  });

  if (message.content[0].type === "text") {
    console.log(message.content[0].text);
  }
  console.log(`Cache creation: ${message.usage.cache_creation_input_tokens}`);
  console.log(`Cache read: ${message.usage.cache_read_input_tokens}`);
}

main();
```

### Extended Thinking

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function main() {
  const message = await client.messages.create({
    model: "claude-sonnet-4-6",
    max_tokens: 16000,
    temperature: 1.0,
    thinking: {
      type: "enabled",
      budget_tokens: 10000,
    },
    messages: [
      {
        role: "user",
        content: "What is the optimal strategy for the Monty Hall problem?",
      },
    ],
  });

  for (const block of message.content) {
    if (block.type === "thinking") {
      console.log("=== THINKING ===");
      console.log(block.thinking);
      console.log("=== END THINKING ===\n");
    } else if (block.type === "text") {
      console.log("=== ANSWER ===");
      console.log(block.text);
    }
  }
}

main();
```

---

## cURL Templates

### Basic Message

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "What is the capital of France?"}
    ]
  }'
```

### Streaming

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  --no-buffer \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "stream": true,
    "messages": [
      {"role": "user", "content": "Tell me a short story."}
    ]
  }'
```

### Tool Use

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the current weather for a location.",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "City and state"},
            "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
          },
          "required": ["location"]
        }
      }
    ],
    "messages": [
      {"role": "user", "content": "What is the weather in San Francisco?"}
    ]
  }'
```

### Vision (URL)

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "image",
            "source": {
              "type": "url",
              "url": "https://example.com/image.jpg"
            }
          },
          {
            "type": "text",
            "text": "Describe what you see in this image."
          }
        ]
      }
    ]
  }'
```

---

## Java Templates

### Basic Message

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.*;

public class BasicMessage {
    public static void main(String[] args) {
        AnthropicClient client = AnthropicOkHttpClient.builder()
            .apiKey(System.getenv("ANTHROPIC_API_KEY"))
            .build();

        Message message = client.messages().create(
            MessageCreateParams.builder()
                .model("claude-sonnet-4-6")
                .maxTokens(1024)
                .addUserMessage("What is the capital of France?")
                .build()
        );

        // Extract text from the first content block
        message.content().stream()
            .filter(block -> block.isText())
            .map(block -> block.asText().text())
            .forEach(System.out::println);

        System.out.printf("Tokens: %d in, %d out%n",
            message.usage().inputTokens(),
            message.usage().outputTokens());
    }
}
```

**Maven dependency:**
```xml
<dependency>
    <groupId>com.anthropic</groupId>
    <artifactId>anthropic-java</artifactId>
    <version>1.0.0</version>
</dependency>
```

**Gradle dependency:**
```groovy
implementation 'com.anthropic:anthropic-java:1.0.0'
```
