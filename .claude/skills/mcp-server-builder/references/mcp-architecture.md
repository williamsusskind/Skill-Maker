# MCP Architecture

## Overview

The Model Context Protocol (MCP) is an open standard that enables AI applications to connect to external data sources, tools, and services through a unified protocol. It follows a client-server architecture where AI hosts connect to lightweight servers that expose capabilities.

## Core Components

### Host
The application running the AI model. Examples:
- **Claude Code** (CLI agent)
- **Claude Desktop** (desktop application)
- **Custom applications** using the Anthropic API with MCP client integration

The host manages one or more MCP clients and controls permissions, security, and user consent.

### Client
A protocol client within the host application that:
- Maintains a 1:1 connection with a single MCP server
- Handles protocol negotiation and capability exchange
- Routes requests and notifications between host and server
- Manages the connection lifecycle

### Server
A lightweight program that exposes capabilities via the MCP protocol:
- **Tools** - Functions the AI can call (similar to API tool use)
- **Resources** - Data the AI can read (files, database records, API responses)
- **Prompts** - Pre-built prompt templates for common tasks

Servers are designed to be focused and composable. A host can connect to many servers simultaneously.

## Protocol Details

### Message Format
MCP uses **JSON-RPC 2.0** as its message format:

```json
// Request
{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {"name": "my_tool", "arguments": {"key": "value"}}}

// Response
{"jsonrpc": "2.0", "id": 1, "result": {"content": [{"type": "text", "text": "Result"}]}}

// Notification (no id, no response expected)
{"jsonrpc": "2.0", "method": "notifications/initialized"}
```

### Connection Lifecycle

1. **Initialize**: Client sends `initialize` request with client info and capabilities
2. **Capability negotiation**: Server responds with its capabilities (tools, resources, prompts)
3. **Initialized notification**: Client sends `notifications/initialized` to confirm
4. **Normal operation**: Request/response and notification exchange
5. **Shutdown**: Clean disconnection

### Capability Negotiation
During initialization, client and server exchange what they support:

**Client capabilities:**
- `roots` - Can provide file system roots
- `sampling` - Can request AI completions

**Server capabilities:**
- `tools` - Server offers callable tools
- `resources` - Server offers readable resources
- `prompts` - Server offers prompt templates
- `logging` - Server can send log messages

## Server Capabilities in Detail

### Tools
Functions that the AI model can call to perform actions:
- Have a name, description, and input schema
- Execute on the server side
- Return results to the AI via the client
- Similar to API tool use but for local/custom services

### Resources
Data that the AI can read:
- Identified by URIs (e.g., `file:///path`, `db://table/id`, `resource://custom`)
- Can be static or dynamic
- Support templates for parameterized URIs (e.g., `users/{id}`)
- Return content with MIME types

### Prompts
Pre-built prompt templates:
- Named templates with optional parameters
- Help standardize common interactions
- Can include context from resources

## Transport Types

### stdio (Standard I/O)
- Server runs as a **child process** of the host
- Communication via **stdin** (client-to-server) and **stdout** (server-to-client)
- Best for: **Local tools**, personal utilities, development
- Simple to set up: just specify command and args
- Server lifecycle managed by the host

```
Host Process
  |
  +-- MCP Client --[stdin/stdout]--> Server Process
```

### HTTP with SSE (Server-Sent Events)
- Server runs as a **web service** (independent process)
- Client connects via HTTP
- Server-to-client streaming via SSE
- Best for: **Shared services**, remote servers, team tools
- Server lifecycle independent of host

```
Host Process
  |
  +-- MCP Client --[HTTP/SSE]--> Server (web service, port 8080)
```

### Choosing a Transport

| Factor | stdio | HTTP+SSE |
|--------|-------|----------|
| Setup complexity | Low | Medium |
| Deployment | Local only | Local or remote |
| Sharing | Single user | Multi-user |
| Security | Process isolation | Network security needed |
| Lifecycle | Managed by host | Independent |
| Best for | Dev tools, local utils | Team services, APIs |

## Security Considerations

- Servers should validate all inputs
- Hosts control which servers can be connected
- User consent required for sensitive operations
- Environment variables for secrets (never hardcode)
- stdio transport inherits host process permissions
- HTTP transport needs proper authentication and TLS for production
