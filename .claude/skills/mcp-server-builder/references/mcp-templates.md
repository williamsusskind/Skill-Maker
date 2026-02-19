# MCP Server Templates

## Python MCP Server (FastMCP)

### Complete Server Template

```python
"""
MCP Server: my-server
Description: [What this server does]
"""

import json
import logging
from mcp.server.fastmcp import FastMCP

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("my-server")

# Create the MCP server
mcp = FastMCP("my-server")


# --- Tools ---

@mcp.tool()
async def my_tool(param: str, count: int = 5) -> str:
    """Describe what this tool does in 2-4 sentences.

    Explain when to use it and any caveats or limitations.
    Include example scenarios where this tool is appropriate.
    """
    logger.info(f"my_tool called with param={param}, count={count}")
    try:
        # Implementation here
        result = {"status": "success", "data": f"Processed {param}", "count": count}
        return json.dumps(result, indent=2)
    except Exception as e:
        logger.error(f"my_tool error: {e}")
        return json.dumps({"error": str(e)})


@mcp.tool()
async def another_tool(query: str) -> str:
    """Search for items matching the query.

    Use this when the user wants to find specific items
    by keyword or pattern. Returns up to 10 matches.
    """
    logger.info(f"another_tool called with query={query}")
    try:
        results = []  # Implementation here
        return json.dumps({"results": results, "total": len(results)})
    except Exception as e:
        logger.error(f"another_tool error: {e}")
        return json.dumps({"error": str(e)})


# --- Resources ---

@mcp.resource("resource://my-data")
async def my_resource() -> str:
    """Provides access to the current dataset summary.

    Returns a JSON summary of available data.
    """
    data = {"total_records": 1000, "last_updated": "2025-01-15"}
    return json.dumps(data)


@mcp.resource("resource://items/{item_id}")
async def get_item(item_id: str) -> str:
    """Retrieves details for a specific item by ID."""
    # Implementation: look up item by ID
    item = {"id": item_id, "name": f"Item {item_id}", "status": "active"}
    return json.dumps(item)


# --- Entry point ---

if __name__ == "__main__":
    mcp.run()
```

### Python Dependencies (requirements.txt)

```
mcp>=1.0.0
httpx>=0.27.0
```

### Running the Python Server

```bash
# Install dependencies
pip install -r requirements.txt

# Run directly (for testing)
python server.py

# Or with uvx (no install needed)
uvx mcp run server.py
```

---

## TypeScript MCP Server

### Complete Server Template

```typescript
/**
 * MCP Server: my-server
 * Description: [What this server does]
 */

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({
  name: "my-server",
  version: "1.0.0",
});

// --- Tools ---

server.tool(
  "my_tool",
  "Describe what this tool does in 2-4 sentences. Explain when to use it and any caveats or limitations. Include example scenarios.",
  {
    param: z.string().describe("Description of this parameter"),
    count: z
      .number()
      .min(1)
      .max(100)
      .default(5)
      .describe("Number of items to process"),
  },
  async ({ param, count }) => {
    try {
      // Implementation here
      const result = {
        status: "success",
        data: `Processed ${param}`,
        count,
      };
      return {
        content: [{ type: "text", text: JSON.stringify(result, null, 2) }],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error: ${error instanceof Error ? error.message : "Unknown error"}`,
          },
        ],
        isError: true,
      };
    }
  }
);

server.tool(
  "another_tool",
  "Search for items matching the query. Use this when the user wants to find specific items by keyword or pattern. Returns up to 10 matches.",
  {
    query: z.string().describe("Search query text"),
  },
  async ({ query }) => {
    try {
      const results: string[] = []; // Implementation here
      return {
        content: [
          {
            type: "text",
            text: JSON.stringify({ results, total: results.length }, null, 2),
          },
        ],
      };
    } catch (error) {
      return {
        content: [
          {
            type: "text",
            text: `Error: ${error instanceof Error ? error.message : "Unknown error"}`,
          },
        ],
        isError: true,
      };
    }
  }
);

// --- Resources ---

server.resource("my-data", "resource://my-data", async (uri) => ({
  contents: [
    {
      uri: uri.href,
      mimeType: "application/json",
      text: JSON.stringify({
        total_records: 1000,
        last_updated: "2025-01-15",
      }),
    },
  ],
}));

// --- Start server ---

const transport = new StdioServerTransport();
await server.connect(transport);
console.error("MCP server running on stdio");
```

### TypeScript Dependencies (package.json)

```json
{
  "name": "my-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "build": "tsc",
    "start": "node dist/server.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0",
    "@types/node": "^20.0.0"
  }
}
```

### TypeScript Config (tsconfig.json)

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ES2022",
    "moduleResolution": "bundler",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"]
}
```

### Running the TypeScript Server

```bash
# Install dependencies
npm install

# Build
npm run build

# Run
npm start

# Or run directly with tsx (no build step)
npx tsx src/server.ts
```

---

## Claude Code Client Configuration

### stdio Transport (Local Server)

Add to `.claude/settings.json` (project-level) or `~/.claude/settings.json` (global):

**Python server:**
```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["path/to/server.py"],
      "env": {
        "API_KEY": "your-api-key-here"
      }
    }
  }
}
```

**Python with uv (no install needed):**
```json
{
  "mcpServers": {
    "my-server": {
      "command": "uvx",
      "args": ["--from", "path/to/project", "my-server"]
    }
  }
}
```

**TypeScript server (compiled):**
```json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["path/to/dist/server.js"],
      "env": {
        "API_KEY": "your-api-key-here"
      }
    }
  }
}
```

**TypeScript server (with tsx, no build):**
```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["tsx", "path/to/src/server.ts"],
      "env": {
        "API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### HTTP Transport (Remote Server)

For servers running as web services:

```json
{
  "mcpServers": {
    "remote-server": {
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

For authenticated remote servers:

```json
{
  "mcpServers": {
    "remote-server": {
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer your-token-here"
      }
    }
  }
}
```

### Configuration Placement

| Location | Scope | When to use |
|----------|-------|-------------|
| `.claude/settings.json` | Project only | Project-specific tools (DB access, project scripts) |
| `~/.claude/settings.json` | All projects | Personal utilities (notes, calendar, general tools) |

### Environment Variables

- Use the `env` field to pass API keys and secrets to the server
- Never hardcode secrets in server code
- For sensitive keys, reference environment variables:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["server.py"],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}",
        "API_KEY": "${MY_API_KEY}"
      }
    }
  }
}
```

---

## Testing Your MCP Server

### Quick Test with MCP Inspector

```bash
# Python server
npx @modelcontextprotocol/inspector python server.py

# TypeScript server
npx @modelcontextprotocol/inspector node dist/server.js
```

This opens a web UI where you can:
- See all registered tools and resources
- Call tools with test inputs
- View responses and errors

### Test with Claude Code

1. Add the server config to `.claude/settings.json`
2. Restart Claude Code (or run `/mcp` to reload)
3. Ask Claude to use your tool: "Use the my_tool to process 'test data'"
4. Verify the tool is called and returns correct results

### Manual stdio Test

```bash
# Send an initialize request
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0.0"}}}' | python server.py
```
