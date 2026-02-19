# Tool Definition Best Practices

## Description Quality Is Critical

The tool `description` field is the single most important factor in whether Claude uses a tool correctly. Claude reads descriptions to decide when and how to call tools.

### Rules for Great Descriptions

1. **Write 3-4+ sentences minimum** per tool description
2. **Explain WHAT** the tool does in concrete terms
3. **Explain WHEN** to use it (and when NOT to)
4. **Note CAVEATS** - limitations, regions, formats, rate limits
5. **Include example scenarios** where the tool applies

### Bad vs Good Descriptions

**Bad:**
```
"Gets weather"
```

**Good:**
```
"Retrieves current weather conditions for a specified location including temperature, humidity, wind speed, and conditions description. Use this tool when the user asks about current weather, temperature, or atmospheric conditions for a specific city or region. Returns temperature in Fahrenheit by default; set the units parameter to 'celsius' for Celsius. This tool only supports locations within the United States and Canada. Do not use this for weather forecasts or historical weather data."
```

**Bad:**
```
"Searches the database"
```

**Good:**
```
"Searches the customer database by name, email, or account ID and returns matching customer records with basic profile information. Use this when the user wants to look up a specific customer or find customers matching certain criteria. Returns up to 20 results per query sorted by relevance. For full customer details including order history, use the get_customer_detail tool with the customer_id from these results. Supports partial name matching and wildcard email searches (e.g., '*@company.com')."
```

## Schema Design Best Practices

### Property Names
- Use descriptive, self-documenting names: `location_city` not `loc`
- Use snake_case consistently
- Avoid abbreviations unless universally understood (`id`, `url`)

### Property Descriptions
- Add a `description` to EVERY property, even obvious ones
- Include format hints: "Date in YYYY-MM-DD format"
- Include valid ranges: "Integer between 1 and 100"
- Include examples: "City name, e.g., 'San Francisco, CA'"

### Type Constraints
- Use `enum` for any finite set of options (status codes, categories, sort orders)
- Use `format` for typed strings: `date-time`, `email`, `uri`, `uuid`
- Use `minimum`/`maximum` for numeric bounds
- Use `minLength`/`maxLength` for string length constraints
- Use `pattern` for regex-validated strings (phone numbers, zip codes)

### Required vs Optional
- Mark parameters as `required` when the tool cannot function without them
- Prefer required fields over optional fields with defaults
- If a parameter has a sensible default, make it optional and document the default in its description
- Group related optional parameters logically

## Tool Result Formatting

### Successful Results
- Return structured JSON in the `tool_result` content
- Include both raw data and a human-readable summary when useful
- Be consistent in response structure across related tools

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01abc",
      "content": "{\"temperature\": 72, \"conditions\": \"Sunny\", \"humidity\": 45, \"summary\": \"72F and sunny with 45% humidity\"}"
    }
  ]
}
```

### Error Results
- Use `is_error: true` for tool failures
- Provide a clear, actionable error message
- Include what went wrong and how to fix it

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01abc",
      "is_error": true,
      "content": "Location 'Atlantis' not found. Please provide a valid US or Canadian city name, e.g., 'New York, NY'."
    }
  ]
}
```

## Common Tool Design Patterns

### CRUD Pattern
Define a family of tools for managing a resource:
- `get_[resource]` - Retrieve a single item by ID
- `list_[resources]` - List/search multiple items with filters
- `create_[resource]` - Create a new item
- `update_[resource]` - Modify an existing item
- `delete_[resource]` - Remove an item

### Search + Detail Pattern
Split broad search from deep detail:
- `search_[resources]` - Returns brief results (name, ID, snippet)
- `get_[resource]_detail` - Returns full record for a specific ID

This avoids returning massive payloads on broad searches.

### Action + Confirmation Pattern
For operations with side effects:
- Tool performs the action and returns a status/confirmation
- Include enough detail in the result for Claude to confirm success to the user
- Return affected record IDs, counts, or summaries

### Composite Pattern
For multi-step workflows:
- Break into focused, single-purpose tools
- Let Claude orchestrate the sequence
- Each tool returns enough context for the next step
