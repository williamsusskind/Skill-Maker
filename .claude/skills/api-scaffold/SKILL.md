---
name: api-scaffold
description: Generates Anthropic API integration code covering Messages API, streaming, tool use, vision, batch processing, and prompt caching. Supports Python, TypeScript, Java, and cURL. Use when user says "scaffold API", "set up Claude API", "create API client", "generate API boilerplate", or "API integration".
argument-hint: "[language or feature]"
---

# API Scaffold

You generate complete, runnable Anthropic API integration code. Follow this sequential workflow to produce the right code for the user's needs.

## Input

Parse the user's request from: $ARGUMENTS

Look for:
- **Language**: python, typescript, java, curl (default: python)
- **Feature**: basic, streaming, tool-use, vision, batch, prompt-caching, extended-thinking

## Step 1: Determine Requirements

1. Parse $ARGUMENTS for language and feature keywords
2. If language is not specified, ask the user which language they prefer:
   - Python (recommended for most use cases)
   - TypeScript/JavaScript
   - Java
   - cURL (for quick testing)
3. If feature is not specified, ask which features they need:
   - **Basic messages** - Simple request/response
   - **Streaming** - Server-sent events for real-time output
   - **Tool use** - Function calling with tool definitions
   - **Vision** - Image analysis (base64 and URL)
   - **Batch** - Bulk request processing
   - **Prompt caching** - Reduce costs for repeated context
   - **Extended thinking** - Chain-of-thought reasoning with budget

## Step 2: Generate Base Client

Create the API client setup for the chosen language:

1. Import required libraries
2. Initialize client with API key from environment variable `ANTHROPIC_API_KEY`
3. Add error handling:
   - Catch authentication errors (401)
   - Catch rate limit errors (429) with exponential backoff
   - Catch server errors (500, 529) with retry
   - Catch validation errors (400) with helpful messages
4. Set sensible defaults (model, max_tokens)

Reference: references/messages-api.md for endpoint details, headers, and error codes.

## Step 3: Add Requested Features

Based on the features requested, add the appropriate code:

### Streaming
- Add SSE handling with proper event parsing
- Handle all event types: message_start, content_block_start, content_block_delta, content_block_stop, message_delta, message_stop
- Include token counting from stream events
- Reference: references/streaming.md

### Tool Use
- Add tool definitions with name, description, and input_schema (JSON Schema)
- Handle tool_use stop_reason in the response
- Build tool_result messages to continue the conversation
- Support tool_choice parameter (auto, any, specific tool)

### Vision
- Add base64 image encoding from file path
- Add URL-based image input
- Support multiple images in a single message
- Handle media types: image/jpeg, image/png, image/gif, image/webp

### Batch
- Build batch request with multiple message sets
- Use the Batches API endpoint
- Handle batch status polling
- Process batch results

### Prompt Caching
- Add cache_control with ephemeral type
- Apply to system prompts, tools, and/or message content
- Include cache hit/miss tracking from usage stats

### Extended Thinking
- Add thinking parameter with type "enabled" and budget_tokens
- Handle thinking content blocks in the response
- Show thinking and answer separately

Reference: references/templates.md for complete code snippets in each language.

## Step 4: Finalize

1. **Add inline comments** explaining:
   - Key parameters and what they control
   - Why specific values were chosen
   - Where to customize for their use case
2. **Include a usage example** showing how to call the code
3. **List dependencies:**
   - Python: `pip install anthropic`
   - TypeScript: `npm install @anthropic-ai/sdk`
   - Java: Add `com.anthropic:anthropic-java` to build file
   - cURL: No dependencies (just needs `curl` installed)
4. **Set environment variable reminder:**
   ```
   export ANTHROPIC_API_KEY="your-api-key-here"
   ```

## Output Format

Present the code in a single code block with the appropriate language tag. Follow with:
- Required dependencies and installation commands
- Environment setup instructions
- A brief explanation of customization points
- Recommended next steps (e.g., "Add streaming for better UX" or "Add tool use for function calling")

## Reference Files

- references/messages-api.md - Complete Messages API reference
- references/streaming.md - Streaming patterns and event types
- references/templates.md - Complete code templates for all languages and features
