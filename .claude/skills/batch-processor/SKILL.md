---
name: batch-processor
description: Sets up Anthropic Message Batches API workflows for bulk processing at 50% cost reduction with 24-hour turnaround. Generates batch request builders, polling logic, and result parsers. Use when user says "set up batch processing", "batch API", "bulk process", "process many requests", or "batch requests".
argument-hint: "[language or use-case]"
---

# Batch Processor

Generate complete Anthropic Message Batches API workflows including request builders, submission scripts, polling logic, result parsers, and error recovery.

## Workflow

### Step 1: Determine Requirements

- Parse `$ARGUMENTS` for language (Python or TypeScript) and use case
- Identify the scope:
  - Number of requests (up to 100,000 per batch)
  - Type of processing (classification, extraction, generation, summarization, etc.)
  - Urgency: Batch API has up to 24-hour turnaround (often much faster)
- Confirm batch is appropriate for the use case:
  - 50% cheaper than real-time Messages API
  - Not suitable for interactive/real-time applications
  - Best for bulk analysis, content generation, data processing

### Step 2: Build Request File

- Generate the JSONL request format where each line is a complete request object
- Format: `{"custom_id": "id", "params": {"model": "...", "max_tokens": N, "messages": [...]}}`
- Include system prompts if needed
- Assign meaningful `custom_id` values that map back to source data
- Consult [references/batch-api.md](references/batch-api.md) for format details and limits

### Step 3: Create Batch Script

- Create the batch submission code using the Anthropic SDK
- Add status polling with exponential backoff (start at 10s, max 5min)
- Alternatively, set up webhook notification if the user prefers
- Handle the batch lifecycle: `created` -> `in_progress` -> `ended`
- Consult [references/batch-patterns.md](references/batch-patterns.md) for implementation patterns

### Step 4: Build Result Parser

- Parse the NDJSON results stream from the completed batch
- Handle all four result types:
  - `succeeded` - Extract the message response
  - `errored` - Log the error details
  - `expired` - Flag for retry
  - `canceled` - Log as skipped
- Map each `custom_id` back to the original request/source data
- Generate a summary report (total, succeeded, failed, expired counts)

### Step 5: Add Error Recovery

- Collect `custom_id` values from errored and expired results
- Rebuild request JSONL for only the failed items
- Submit as a new batch for retry
- Merge results from the original and retry batches
- Add exponential backoff for rate limit handling
- Log all errors with enough context to debug

### Step 6: Output

Deliver the following:

1. **Batch request builder** - Utility to convert source data into JSONL request format
2. **Batch submission script** - Submit batch and poll for completion
3. **Result parser** - Process results and generate summary report
4. **Error recovery utility** - Retry failed requests and merge results
5. **Usage instructions** - End-to-end walkthrough of the batch workflow
