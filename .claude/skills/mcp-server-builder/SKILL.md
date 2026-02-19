---
name: mcp-server-builder
description: Scaffolds Model Context Protocol (MCP) servers in Python or TypeScript with transport configuration, tool and resource definitions, and client setup. Use when user says "create MCP server", "build MCP server", "scaffold MCP", "MCP integration", or "model context protocol".
argument-hint: "[language and purpose]"
---

# MCP Server Builder

Scaffold a complete Model Context Protocol server with tools, resources, transport configuration, and Claude Code client setup.

## Workflow

### Step 1: Determine Requirements

- Parse `$ARGUMENTS` for language (`python` or `typescript`) and server purpose
- If language is not specified, ask the user or default to Python (FastMCP)
- Identify what tools the server should expose (functions Claude can call)
- Identify what resources the server should expose (data Claude can read)
- Determine transport type:
  - **stdio**: Local subprocess, best for personal tools and local integrations
  - **HTTP+SSE**: Web service, best for shared/remote services
- Consult [references/mcp-architecture.md](references/mcp-architecture.md) for protocol details

### Step 2: Scaffold Server

- Create the server entry file with proper MCP SDK imports and setup
- Configure the chosen transport layer
- Set up proper error handling and logging
- Add dependency/package configuration (requirements.txt or package.json)
- Consult [references/mcp-templates.md](references/mcp-templates.md) for complete starter templates

### Step 3: Define Tools

- Create tool definitions with descriptive names and thorough descriptions
- Add input schemas with validation for every parameter
- Implement tool handlers with:
  - Input validation before processing
  - Proper error handling (return errors as content with `isError: true`, never throw)
  - Timeout handling for external service calls
  - Logging for debugging
- Consult [references/mcp-tools.md](references/mcp-tools.md) for schema format and handler patterns

### Step 4: Define Resources (if needed)

- Add resource URIs following the `resource://` or custom scheme pattern
- Implement resource handlers that return content
- Configure resource templates for dynamic content (e.g., `resource://users/{id}`)
- Add appropriate MIME types for returned content

### Step 5: Generate Client Config

- Create Claude Code MCP client configuration for `.claude/settings.json` or `~/.claude/settings.json`
- Set the `command` and `args` for stdio transport, or `url` for HTTP transport
- Include `env` block for any required API keys or secrets
- Provide instructions for where to place the config (project-level vs global)
- Consult [references/mcp-templates.md](references/mcp-templates.md) for config format

### Step 6: Output

Deliver the following files and instructions:

1. **Server file(s)** - Complete, runnable MCP server code
2. **Dependency file** - requirements.txt or package.json
3. **Client config JSON** - Ready to add to Claude Code settings
4. **Setup instructions** - How to install dependencies, start the server, and test it
5. **Test commands** - How to verify the server works before connecting Claude Code
