# Anthropic Message Batches API

## Overview

The Message Batches API allows you to process large volumes of messages asynchronously at a 50% cost reduction compared to the real-time Messages API. Batches are processed within 24 hours (often much faster) and support up to 100,000 requests per batch.

**Key benefits:**
- **50% cost reduction** on all models
- **Up to 100,000 requests** per batch
- **Same parameters** as the Messages API per request
- **Results within 24 hours** (typically much faster)

**When to use batch processing:**
- Bulk content analysis or classification
- Large-scale data extraction
- Batch content generation
- Any non-interactive, high-volume workload

**When NOT to use batch processing:**
- Interactive/real-time applications
- Low-latency requirements
- Single or very few requests
- Workflows needing immediate responses

## API Endpoints

### Create a Batch
```
POST https://api.anthropic.com/v1/messages/batches
Content-Type: application/json
x-api-key: YOUR_API_KEY
anthropic-version: 2023-06-01
```

**Request body:**
```json
{
  "requests": [
    {
      "custom_id": "req-1",
      "params": {
        "model": "claude-sonnet-4-6",
        "max_tokens": 1024,
        "messages": [
          {"role": "user", "content": "Classify this text: ..."}
        ]
      }
    }
  ]
}
```

**Response:**
```json
{
  "id": "msgbatch_01ABC123",
  "type": "message_batch",
  "processing_status": "in_progress",
  "request_counts": {
    "processing": 100,
    "succeeded": 0,
    "errored": 0,
    "canceled": 0,
    "expired": 0
  },
  "created_at": "2025-01-15T10:00:00Z",
  "ended_at": null,
  "expires_at": "2025-01-16T10:00:00Z",
  "results_url": null
}
```

### Get Batch Status
```
GET https://api.anthropic.com/v1/messages/batches/{batch_id}
```

### Get Batch Results
```
GET https://api.anthropic.com/v1/messages/batches/{batch_id}/results
```

Returns NDJSON (newline-delimited JSON) stream when batch status is `ended`.

### List Batches
```
GET https://api.anthropic.com/v1/messages/batches
```

### Cancel a Batch
```
POST https://api.anthropic.com/v1/messages/batches/{batch_id}/cancel
```

## Request Format

Each request in the batch is a JSON object with:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `custom_id` | string | Yes | Your unique identifier for this request (max 64 chars). Used to match results. |
| `params` | object | Yes | Same parameters as the Messages API. |

### params object

Supports all Messages API parameters:
- `model` (required) - Model to use
- `max_tokens` (required) - Max tokens in response
- `messages` (required) - Message array
- `system` - System prompt
- `temperature` - Sampling temperature
- `top_p` - Top-p sampling
- `top_k` - Top-k sampling
- `stop_sequences` - Stop sequences
- `tools` - Tool definitions
- `tool_choice` - Tool choice config
- `metadata` - Request metadata

### JSONL Format (for file-based submission)

When building request files, use JSONL format (one JSON object per line):

```
{"custom_id": "req-1", "params": {"model": "claude-sonnet-4-6", "max_tokens": 1024, "messages": [{"role": "user", "content": "Hello"}]}}
{"custom_id": "req-2", "params": {"model": "claude-sonnet-4-6", "max_tokens": 1024, "messages": [{"role": "user", "content": "World"}]}}
{"custom_id": "req-3", "params": {"model": "claude-sonnet-4-6", "max_tokens": 1024, "system": "You are a classifier.", "messages": [{"role": "user", "content": "Classify: ..."}]}}
```

**Important:** Each line must be valid JSON. No trailing commas, no multi-line formatting.

## Batch Status Lifecycle

```
created --> in_progress --> ended
                |
                +--> canceling --> canceled
                |
                +--> expired (after 24 hours)
```

| Status | Description |
|--------|-------------|
| `created` | Batch received, queued for processing |
| `in_progress` | Requests are being processed |
| `ended` | All requests completed (check individual results) |
| `canceling` | Cancel requested, finishing in-flight requests |
| `canceled` | Batch canceled, some results may be available |
| `expired` | Batch exceeded 24-hour time limit |

## Result Format

Results are returned as NDJSON (newline-delimited JSON):

### Succeeded Result
```json
{
  "custom_id": "req-1",
  "result": {
    "type": "succeeded",
    "message": {
      "id": "msg_01ABC",
      "type": "message",
      "role": "assistant",
      "content": [
        {"type": "text", "text": "Classification: positive sentiment"}
      ],
      "model": "claude-sonnet-4-6",
      "stop_reason": "end_turn",
      "usage": {
        "input_tokens": 25,
        "output_tokens": 8
      }
    }
  }
}
```

### Errored Result
```json
{
  "custom_id": "req-2",
  "result": {
    "type": "errored",
    "error": {
      "type": "invalid_request_error",
      "message": "max_tokens must be a positive integer"
    }
  }
}
```

### Expired Result
```json
{
  "custom_id": "req-3",
  "result": {
    "type": "expired"
  }
}
```

### Canceled Result
```json
{
  "custom_id": "req-4",
  "result": {
    "type": "canceled"
  }
}
```

## Result Types Summary

| Type | Description | Action |
|------|-------------|--------|
| `succeeded` | Request completed successfully | Extract response from `message` |
| `errored` | Request failed with an error | Check `error.message`, fix and retry |
| `expired` | Request hit the 24-hour deadline | Retry in a new batch |
| `canceled` | Batch was canceled before this request ran | Retry in a new batch |

## Limits and Constraints

- **Maximum 100,000 requests** per batch
- Each request has the same limits as the real-time Messages API (model-specific token limits)
- Batches **expire after 24 hours** if not completed
- **custom_id** must be unique within a batch (max 64 characters)
- Rate limits apply to batch creation (not individual requests within a batch)
- Results are available for **29 days** after batch completion

## Pricing

Batch processing costs **50% less** than standard Messages API pricing for all models:

| Model | Standard (per 1M tokens) | Batch (per 1M tokens) |
|-------|--------------------------|----------------------|
| Claude Opus | Input: $15 / Output: $75 | Input: $7.50 / Output: $37.50 |
| Claude Sonnet | Input: $3 / Output: $15 | Input: $1.50 / Output: $7.50 |
| Claude Haiku | Input: $0.25 / Output: $1.25 | Input: $0.125 / Output: $0.625 |

*Pricing as of early 2025. Check Anthropic's pricing page for current rates.*
