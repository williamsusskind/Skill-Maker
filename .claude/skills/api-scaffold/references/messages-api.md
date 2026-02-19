# Anthropic Messages API Reference

## Endpoint

```
POST https://api.anthropic.com/v1/messages
```

## Required Headers

| Header | Value | Description |
|--------|-------|-------------|
| `x-api-key` | `sk-ant-...` | Your Anthropic API key |
| `anthropic-version` | `2023-06-01` | API version string |
| `content-type` | `application/json` | Request content type |

## Request Body

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `model` | string | Model ID to use |
| `max_tokens` | integer | Maximum tokens in the response (1-128000) |
| `messages` | array | Array of message objects |

### Optional Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `system` | string or array | none | System prompt (string or content blocks) |
| `tools` | array | none | Tool definitions for function calling |
| `tool_choice` | object | auto | How Claude selects tools: auto, any, or specific |
| `temperature` | float | 1.0 | Randomness (0.0-1.0) |
| `top_p` | float | none | Nucleus sampling threshold |
| `top_k` | integer | none | Top-k sampling |
| `stop_sequences` | array | none | Strings that stop generation |
| `stream` | boolean | false | Enable streaming via SSE |
| `metadata` | object | none | Request metadata (e.g., user_id) |
| `thinking` | object | none | Extended thinking configuration |

## Message Format

Each message in the `messages` array:

```json
{
  "role": "user" | "assistant",
  "content": "string" | [content_blocks]
}
```

### Content Block Types

**Text block:**
```json
{
  "type": "text",
  "text": "Hello, how are you?"
}
```

**Image block (base64):**
```json
{
  "type": "image",
  "source": {
    "type": "base64",
    "media_type": "image/jpeg",
    "data": "base64_encoded_string"
  }
}
```

**Image block (URL):**
```json
{
  "type": "image",
  "source": {
    "type": "url",
    "url": "https://example.com/image.jpg"
  }
}
```

**Tool use block (in assistant messages):**
```json
{
  "type": "tool_use",
  "id": "toolu_01ABC123",
  "name": "get_weather",
  "input": {"location": "San Francisco"}
}
```

**Tool result block (in user messages):**
```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01ABC123",
  "content": "72°F, sunny"
}
```

## Tool Definitions

```json
{
  "name": "get_weather",
  "description": "Get the current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "City and state (e.g., San Francisco, CA)"
      },
      "unit": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "Temperature unit"
      }
    },
    "required": ["location"]
  }
}
```

### Tool Choice

```json
{"type": "auto"}           // Claude decides (default)
{"type": "any"}            // Claude must use a tool
{"type": "tool", "name": "get_weather"}  // Force specific tool
```

## Response Format

```json
{
  "id": "msg_01ABC123",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "The response text..."
    }
  ],
  "model": "claude-sonnet-4-6",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 25,
    "output_tokens": 150,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  }
}
```

### Stop Reasons

| Value | Meaning |
|-------|---------|
| `end_turn` | Claude finished naturally |
| `max_tokens` | Hit the max_tokens limit |
| `stop_sequence` | Hit a stop sequence |
| `tool_use` | Claude wants to use a tool |

## Available Models

| Model | ID | Best For |
|-------|----|----------|
| Claude Opus 4.6 | `claude-opus-4-6` | Complex reasoning, nuanced tasks |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Balanced performance and cost |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast, cost-effective tasks |

## Prompt Caching

Add `cache_control` to system prompts, tools, or messages to cache them:

```json
{
  "system": [
    {
      "type": "text",
      "text": "You are a helpful assistant with extensive knowledge...",
      "cache_control": {"type": "ephemeral"}
    }
  ]
}
```

Caching works on:
- `system` content blocks
- `tools` array entries
- `messages` content blocks (last block in a turn)

Cache benefits:
- Cached tokens cost 90% less on reads
- Cache creation costs 25% more (one-time)
- Cache TTL is 5 minutes (refreshed on use)

Usage stats for caching:
- `cache_creation_input_tokens`: Tokens written to cache (first request)
- `cache_read_input_tokens`: Tokens read from cache (subsequent requests)

## Extended Thinking

Enable Claude's extended thinking for complex reasoning:

```json
{
  "thinking": {
    "type": "enabled",
    "budget_tokens": 10000
  }
}
```

- `budget_tokens`: Maximum tokens for thinking (min 1024, counts against max_tokens)
- Response includes `thinking` content blocks before the text response
- Thinking blocks contain Claude's step-by-step reasoning
- Set `temperature` to 1.0 when using thinking (required)

## Error Codes

| Code | Meaning | Action |
|------|---------|--------|
| 400 | Invalid request | Fix request body (check model, messages format) |
| 401 | Unauthorized | Check API key |
| 403 | Forbidden | Check permissions/plan |
| 404 | Not found | Check endpoint URL |
| 429 | Rate limited | Back off exponentially, check rate limit headers |
| 500 | Server error | Retry with backoff |
| 529 | Overloaded | Retry with longer backoff |

### Rate Limit Headers

| Header | Description |
|--------|-------------|
| `retry-after` | Seconds to wait before retrying |
| `x-ratelimit-limit-requests` | Request limit per minute |
| `x-ratelimit-remaining-requests` | Remaining requests |
| `x-ratelimit-limit-tokens` | Token limit per minute |
| `x-ratelimit-remaining-tokens` | Remaining tokens |
