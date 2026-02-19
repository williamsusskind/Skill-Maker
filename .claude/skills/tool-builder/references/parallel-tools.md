# Parallel Tool Use

## How Parallel Tool Use Works

When parallel tool use is enabled (the default), Claude can return multiple `tool_use` content blocks in a single assistant response. The client application then:

1. Receives the response with multiple `tool_use` blocks
2. Executes all tool calls (ideally in parallel)
3. Returns all `tool_result` blocks in a single `user` message
4. Claude processes all results together and generates a final response

### Message Flow Example

**Assistant response (multiple tool_use):**
```json
{
  "role": "assistant",
  "content": [
    {
      "type": "tool_use",
      "id": "toolu_weather",
      "name": "get_weather",
      "input": {"city": "San Francisco"}
    },
    {
      "type": "tool_use",
      "id": "toolu_stocks",
      "name": "get_stock_price",
      "input": {"symbol": "AAPL"}
    }
  ]
}
```

**User message (all results together):**
```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_weather",
      "content": "{\"temp\": 65, \"conditions\": \"Foggy\"}"
    },
    {
      "type": "tool_result",
      "tool_use_id": "toolu_stocks",
      "content": "{\"price\": 178.50, \"change\": \"+1.2%\"}"
    }
  ]
}
```

## Enabling and Disabling Parallel Tool Use

### Default Behavior
Parallel tool use is **enabled by default**. No special configuration needed.

### Disable Globally (for auto mode)
```json
{
  "tool_choice": {
    "type": "auto",
    "disable_parallel_tool_use": true
  }
}
```

### Disable for a Forced Tool
```json
{
  "tool_choice": {
    "type": "tool",
    "name": "specific_tool",
    "disable_parallel_tool_use": true
  }
}
```

### Disable with "any" mode
```json
{
  "tool_choice": {
    "type": "any",
    "disable_parallel_tool_use": true
  }
}
```

## When Parallel Tool Use Is Beneficial

### Independent Data Fetches
Tools that retrieve unrelated data can all run at once:
- Weather + stock prices + news headlines
- User profile + order history + recommendations
- Multiple search queries across different data sources

### Bulk Operations on Independent Items
When processing multiple items that don't affect each other:
- Looking up details for 5 different products
- Checking availability across multiple stores
- Fetching metadata for several URLs

### Multi-Source Aggregation
When Claude needs to synthesize information from multiple sources:
- Comparing prices across retailers
- Gathering data for a report from different APIs
- Cross-referencing information from multiple databases

## When to Disable Parallel Tool Use

### Sequential Dependencies
When one tool's output is needed as input for the next:
- Search for a customer, then fetch their order history
- Create a record, then update it with additional fields
- Authenticate first, then make an authorized request

### Rate-Limited APIs
When parallel calls would exceed rate limits:
- APIs with strict per-second quotas
- Services that throttle concurrent connections
- Third-party APIs with usage caps

### Ordering Guarantees
When operations must happen in a specific order:
- Database transactions that must be sequential
- Workflow steps with state dependencies
- Audit logging that requires chronological order

### Side-Effect Conflicts
When parallel execution could cause conflicts:
- Two tools writing to the same resource
- Tools that modify shared state
- Operations that need exclusive locks

## Design Tips for Parallel-Friendly Tools

1. **Make tools stateless** - Each tool call should be independent; don't rely on side effects from previous calls
2. **Avoid implicit dependencies** - Tool B should not assume Tool A ran first
3. **Return complete context** - Each result should contain enough information for Claude to use it without needing the input of other parallel calls
4. **Use unique identifiers** - Return IDs and labels so Claude can match results to the right context
5. **Handle failures independently** - One tool failing should not invalidate other parallel results
6. **Design for idempotency** - Where possible, make tools safe to retry without side effects
