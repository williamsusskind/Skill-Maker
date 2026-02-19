# MCP Tool Definitions

## Tool Schema Format

Each MCP tool is defined with a name, description, and JSON Schema for its inputs:

```json
{
  "name": "tool_name",
  "description": "What the tool does, when to use it, and any caveats. Write 2-4 sentences minimum for best results.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "param1": {
        "type": "string",
        "description": "What this parameter is for"
      },
      "param2": {
        "type": "integer",
        "description": "What this parameter controls",
        "minimum": 1,
        "maximum": 100
      }
    },
    "required": ["param1"]
  }
}
```

**Key differences from Anthropic API tool definitions:**
- MCP uses `inputSchema` (camelCase), not `input_schema` (snake_case)
- The schema format itself is identical JSON Schema

## Tool Handler Patterns

### Python (FastMCP)

FastMCP uses decorators and type hints for clean tool definitions:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("my-server")

@mcp.tool()
async def search_files(query: str, max_results: int = 10) -> str:
    """Search files in the project directory by content.

    Use this when the user wants to find files containing specific text,
    code patterns, or keywords. Returns file paths and matching line numbers.
    Limited to the current project directory for security.
    """
    # Implementation
    results = await do_search(query, max_results)
    return json.dumps(results)
```

**Type mapping:**
- `str` -> `{"type": "string"}`
- `int` -> `{"type": "integer"}`
- `float` -> `{"type": "number"}`
- `bool` -> `{"type": "boolean"}`
- `list[str]` -> `{"type": "array", "items": {"type": "string"}}`
- Default values make parameters optional

### TypeScript (MCP SDK)

TypeScript uses Zod schemas for type-safe tool definitions:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({
  name: "my-server",
  version: "1.0.0"
});

server.tool(
  "search_files",
  "Search files in the project directory by content. Use this when the user wants to find files containing specific text, code patterns, or keywords.",
  {
    query: z.string().describe("Search query text or regex pattern"),
    max_results: z.number().min(1).max(100).default(10).describe("Maximum results to return")
  },
  async ({ query, max_results }) => {
    // Implementation
    const results = await doSearch(query, max_results);
    return {
      content: [
        {
          type: "text",
          text: JSON.stringify(results, null, 2)
        }
      ]
    };
  }
);
```

## Return Value Format

### Successful Results

Tools return content as an array of content blocks:

```typescript
// Text result
return {
  content: [
    { type: "text", text: "Operation completed successfully. Created 3 records." }
  ]
};

// JSON result
return {
  content: [
    { type: "text", text: JSON.stringify({ id: "123", status: "created" }) }
  ]
};

// Image result
return {
  content: [
    { type: "image", data: base64EncodedData, mimeType: "image/png" }
  ]
};

// Mixed content
return {
  content: [
    { type: "text", text: "Here is the chart:" },
    { type: "image", data: chartBase64, mimeType: "image/png" }
  ]
};
```

### Error Results

Return errors as content with `isError: true` instead of throwing:

```typescript
// Correct - return error as content
return {
  content: [
    { type: "text", text: "Error: File not found at path '/data/missing.csv'. Verify the path exists." }
  ],
  isError: true
};
```

```python
# Correct - return error as content in Python
@mcp.tool()
async def read_file(path: str) -> str:
    try:
        content = await read(path)
        return content
    except FileNotFoundError:
        # Return error message, don't raise
        raise McpError(f"File not found: {path}. Check the path and try again.")
```

**Never do this:**
```typescript
// Wrong - don't throw unhandled exceptions
throw new Error("File not found");
```

## Error Handling Best Practices

1. **Validate inputs before processing**
   - Check required fields are present and non-empty
   - Validate formats (URLs, emails, file paths)
   - Check ranges and constraints

2. **Handle external service failures gracefully**
   - Catch network errors, timeouts, auth failures
   - Return helpful error messages, not stack traces
   - Include what the user can do to fix the issue

3. **Provide actionable error messages**
   - Bad: `"Error: 404"`
   - Good: `"Error: Repository 'my-repo' not found. Check the repository name and ensure you have access."`

4. **Log for debugging**
   - Use the MCP logging capability to send debug info
   - Log request parameters, external API calls, and error details
   - Don't log sensitive data (API keys, passwords)

## Tool Design Best Practices

1. **One tool, one job** - Keep tools focused on a single operation
2. **Descriptive names** - Use verb_noun format: `search_files`, `create_ticket`, `get_status`
3. **Thorough descriptions** - Write 2-4+ sentences explaining what, when, and caveats
4. **Describe every parameter** - Add description to all properties in the schema
5. **Use constraints** - enums, min/max, patterns, format specifiers
6. **Handle timeouts** - Set reasonable timeouts for external calls
7. **Be idempotent when possible** - Safe to retry without side effects
8. **Return structured data** - JSON is preferred over plain text for programmatic use
