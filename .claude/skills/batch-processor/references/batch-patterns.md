# Batch Processing Implementation Patterns

## Request Builder Pattern

### Python - Build Batch Requests from Data

```python
import json
from typing import Any


def build_batch_requests(
    items: list[str],
    system_prompt: str = "",
    model: str = "claude-sonnet-4-6",
    max_tokens: int = 1024,
    temperature: float = 1.0,
    id_prefix: str = "req",
) -> list[dict[str, Any]]:
    """Build a list of batch request objects from input items.

    Args:
        items: List of user message strings to process
        system_prompt: Optional system prompt applied to all requests
        model: Model to use for all requests
        max_tokens: Max tokens per response
        temperature: Sampling temperature
        id_prefix: Prefix for custom_id values

    Returns:
        List of request dictionaries ready for batch submission
    """
    requests = []
    for i, item in enumerate(items):
        request = {
            "custom_id": f"{id_prefix}-{i:06d}",
            "params": {
                "model": model,
                "max_tokens": max_tokens,
                "temperature": temperature,
                "messages": [{"role": "user", "content": item}],
            },
        }
        if system_prompt:
            request["params"]["system"] = system_prompt
        requests.append(request)
    return requests


def write_jsonl(requests: list[dict], output_path: str) -> None:
    """Write requests to a JSONL file."""
    with open(output_path, "w") as f:
        for request in requests:
            f.write(json.dumps(request) + "\n")
    print(f"Wrote {len(requests)} requests to {output_path}")


# Usage
items = [
    "Classify the sentiment of: 'I love this product!'",
    "Classify the sentiment of: 'Terrible experience.'",
    "Classify the sentiment of: 'It was okay, nothing special.'",
]
requests = build_batch_requests(
    items,
    system_prompt="You are a sentiment classifier. Respond with exactly one word: positive, negative, or neutral.",
    model="claude-haiku-3-5-20241022",
    max_tokens=10,
)
write_jsonl(requests, "batch_requests.jsonl")
```

### Python - Build from CSV/Structured Data

```python
import csv
import json


def build_from_csv(
    csv_path: str,
    content_column: str,
    id_column: str = None,
    system_prompt: str = "",
    model: str = "claude-sonnet-4-6",
    max_tokens: int = 1024,
) -> list[dict]:
    """Build batch requests from a CSV file.

    Args:
        csv_path: Path to CSV file
        content_column: Column name containing the text to process
        id_column: Column name to use as custom_id (or auto-generate)
        system_prompt: System prompt for all requests
        model: Model to use
        max_tokens: Max tokens per response
    """
    requests = []
    with open(csv_path, "r") as f:
        reader = csv.DictReader(f)
        for i, row in enumerate(reader):
            custom_id = row[id_column] if id_column and id_column in row else f"row-{i:06d}"
            request = {
                "custom_id": custom_id,
                "params": {
                    "model": model,
                    "max_tokens": max_tokens,
                    "messages": [{"role": "user", "content": row[content_column]}],
                },
            }
            if system_prompt:
                request["params"]["system"] = system_prompt
            requests.append(request)
    return requests
```

---

## Batch Submission and Polling Pattern

### Python - Submit and Poll with SDK

```python
import time
import anthropic


client = anthropic.Anthropic()


def submit_batch(requests: list[dict]) -> str:
    """Submit a batch and return the batch ID.

    Args:
        requests: List of request objects

    Returns:
        Batch ID string
    """
    batch = client.messages.batches.create(requests=requests)
    print(f"Batch created: {batch.id}")
    print(f"  Status: {batch.processing_status}")
    print(f"  Requests: {batch.request_counts.processing} processing")
    print(f"  Expires: {batch.expires_at}")
    return batch.id


def poll_batch(
    batch_id: str,
    initial_delay: float = 10,
    max_delay: float = 300,
    backoff_factor: float = 2,
    verbose: bool = True,
) -> anthropic.types.MessageBatch:
    """Poll a batch until completion with exponential backoff.

    Args:
        batch_id: The batch ID to poll
        initial_delay: Initial delay between polls in seconds
        max_delay: Maximum delay between polls in seconds
        backoff_factor: Multiply delay by this factor each iteration
        verbose: Print status updates

    Returns:
        The completed batch object
    """
    delay = initial_delay
    start_time = time.time()

    while True:
        batch = client.messages.batches.retrieve(batch_id)
        elapsed = time.time() - start_time

        if verbose:
            counts = batch.request_counts
            print(
                f"  [{elapsed:.0f}s] Status: {batch.processing_status} | "
                f"Succeeded: {counts.succeeded} | "
                f"Errored: {counts.errored} | "
                f"Processing: {counts.processing}"
            )

        if batch.processing_status == "ended":
            if verbose:
                print(f"Batch completed in {elapsed:.0f}s")
            return batch

        if batch.processing_status in ("canceled", "expired"):
            if verbose:
                print(f"Batch {batch.processing_status} after {elapsed:.0f}s")
            return batch

        time.sleep(delay)
        delay = min(delay * backoff_factor, max_delay)


def submit_and_wait(requests: list[dict], **poll_kwargs) -> anthropic.types.MessageBatch:
    """Submit a batch and wait for completion.

    Args:
        requests: List of request objects
        **poll_kwargs: Arguments passed to poll_batch

    Returns:
        The completed batch object
    """
    batch_id = submit_batch(requests)
    return poll_batch(batch_id, **poll_kwargs)
```

---

## Result Processing Pattern

### Python - Process and Summarize Results

```python
import json
from collections import defaultdict


def process_results(batch_id: str) -> dict:
    """Process batch results and return organized data.

    Args:
        batch_id: The completed batch ID

    Returns:
        Dictionary with categorized results and summary
    """
    results = {
        "succeeded": [],
        "errored": [],
        "expired": [],
        "canceled": [],
    }

    for result in client.messages.batches.results(batch_id):
        result_type = result.result.type

        if result_type == "succeeded":
            # Extract the text response
            message = result.result.message
            text_content = ""
            for block in message.content:
                if block.type == "text":
                    text_content += block.text

            results["succeeded"].append({
                "custom_id": result.custom_id,
                "response": text_content,
                "usage": {
                    "input_tokens": message.usage.input_tokens,
                    "output_tokens": message.usage.output_tokens,
                },
                "stop_reason": message.stop_reason,
            })

        elif result_type == "errored":
            results["errored"].append({
                "custom_id": result.custom_id,
                "error_type": result.result.error.type,
                "error_message": result.result.error.message,
            })

        elif result_type == "expired":
            results["expired"].append({
                "custom_id": result.custom_id,
            })

        elif result_type == "canceled":
            results["canceled"].append({
                "custom_id": result.custom_id,
            })

    # Generate summary
    total = sum(len(v) for v in results.values())
    total_input_tokens = sum(r["usage"]["input_tokens"] for r in results["succeeded"])
    total_output_tokens = sum(r["usage"]["output_tokens"] for r in results["succeeded"])

    results["summary"] = {
        "total": total,
        "succeeded": len(results["succeeded"]),
        "errored": len(results["errored"]),
        "expired": len(results["expired"]),
        "canceled": len(results["canceled"]),
        "total_input_tokens": total_input_tokens,
        "total_output_tokens": total_output_tokens,
    }

    return results


def print_summary(results: dict) -> None:
    """Print a human-readable summary of batch results."""
    s = results["summary"]
    print(f"\n{'='*50}")
    print(f"Batch Results Summary")
    print(f"{'='*50}")
    print(f"Total requests:  {s['total']}")
    print(f"  Succeeded:     {s['succeeded']}")
    print(f"  Errored:       {s['errored']}")
    print(f"  Expired:       {s['expired']}")
    print(f"  Canceled:      {s['canceled']}")
    print(f"Token usage:")
    print(f"  Input tokens:  {s['total_input_tokens']:,}")
    print(f"  Output tokens: {s['total_output_tokens']:,}")

    if s["errored"] > 0:
        print(f"\nErrors:")
        for err in results["errored"][:10]:
            print(f"  [{err['custom_id']}] {err['error_type']}: {err['error_message']}")
        if s["errored"] > 10:
            print(f"  ... and {s['errored'] - 10} more errors")


def save_results(results: dict, output_path: str) -> None:
    """Save results to a JSON file."""
    with open(output_path, "w") as f:
        json.dump(results, f, indent=2)
    print(f"Results saved to {output_path}")
```

---

## Error Recovery Pattern

### Python - Retry Failed Requests

```python
def collect_failed_ids(results: dict) -> list[str]:
    """Collect custom_ids from errored and expired results."""
    failed = []
    for item in results["errored"]:
        failed.append(item["custom_id"])
    for item in results["expired"]:
        failed.append(item["custom_id"])
    return failed


def rebuild_failed_requests(
    original_requests: list[dict],
    failed_ids: set[str],
) -> list[dict]:
    """Rebuild request objects for only the failed custom_ids.

    Args:
        original_requests: The original batch request list
        failed_ids: Set of custom_ids that need retry

    Returns:
        New request list for retry batch
    """
    retry_requests = []
    for req in original_requests:
        if req["custom_id"] in failed_ids:
            # Create a new request with retry prefix
            retry_req = {
                "custom_id": f"retry-{req['custom_id']}",
                "params": req["params"],
            }
            retry_requests.append(retry_req)
    return retry_requests


def merge_results(original: dict, retry: dict) -> dict:
    """Merge retry results into original results.

    Replaces errored/expired entries with succeeded retry results.
    """
    # Build a map of retry results by original custom_id
    retry_map = {}
    for item in retry["succeeded"]:
        # Strip "retry-" prefix to get original ID
        original_id = item["custom_id"].replace("retry-", "", 1)
        retry_map[original_id] = item
        # Fix the custom_id back to original
        item["custom_id"] = original_id

    # Replace errored/expired with retry successes
    merged = {
        "succeeded": list(original["succeeded"]),
        "errored": [],
        "expired": [],
        "canceled": list(original["canceled"]),
    }

    for item in original["errored"]:
        if item["custom_id"] in retry_map:
            merged["succeeded"].append(retry_map[item["custom_id"]])
        else:
            merged["errored"].append(item)

    for item in original["expired"]:
        if item["custom_id"] in retry_map:
            merged["succeeded"].append(retry_map[item["custom_id"]])
        else:
            merged["expired"].append(item)

    # Add any new errors from retry batch
    for item in retry["errored"]:
        item["custom_id"] = item["custom_id"].replace("retry-", "", 1)
        merged["errored"].append(item)

    for item in retry["expired"]:
        item["custom_id"] = item["custom_id"].replace("retry-", "", 1)
        merged["expired"].append(item)

    # Recalculate summary
    total = sum(len(v) for k, v in merged.items() if k != "summary")
    total_input = sum(r["usage"]["input_tokens"] for r in merged["succeeded"])
    total_output = sum(r["usage"]["output_tokens"] for r in merged["succeeded"])

    merged["summary"] = {
        "total": total,
        "succeeded": len(merged["succeeded"]),
        "errored": len(merged["errored"]),
        "expired": len(merged["expired"]),
        "canceled": len(merged["canceled"]),
        "total_input_tokens": total_input,
        "total_output_tokens": total_output,
    }

    return merged
```

---

## Complete End-to-End Workflow

```python
import json
import anthropic

client = anthropic.Anthropic()


def run_batch_workflow(
    items: list[str],
    system_prompt: str = "",
    model: str = "claude-sonnet-4-6",
    max_tokens: int = 1024,
    output_path: str = "batch_results.json",
    max_retries: int = 1,
):
    """Run a complete batch workflow: build, submit, poll, process, retry."""

    # Step 1: Build requests
    print("Building batch requests...")
    requests = build_batch_requests(items, system_prompt, model, max_tokens)
    print(f"  Built {len(requests)} requests")

    # Step 2: Submit and wait
    print("Submitting batch...")
    batch = submit_and_wait(requests)

    # Step 3: Process results
    print("Processing results...")
    results = process_results(batch.id)
    print_summary(results)

    # Step 4: Retry failures (if any)
    retry_count = 0
    while (results["summary"]["errored"] > 0 or results["summary"]["expired"] > 0) and retry_count < max_retries:
        retry_count += 1
        failed_ids = set(collect_failed_ids(results))
        print(f"\nRetry attempt {retry_count}: {len(failed_ids)} failed requests")

        retry_requests = rebuild_failed_requests(requests, failed_ids)
        if not retry_requests:
            break

        retry_batch = submit_and_wait(retry_requests)
        retry_results = process_results(retry_batch.id)
        results = merge_results(results, retry_results)
        print_summary(results)

    # Step 5: Save final results
    save_results(results, output_path)
    print(f"\nWorkflow complete. Results saved to {output_path}")

    return results


# Example usage
if __name__ == "__main__":
    texts = [
        "The new restaurant downtown is absolutely fantastic!",
        "I waited 3 hours and nobody helped me.",
        "The product works as described, nothing more.",
        # ... thousands more items
    ]

    results = run_batch_workflow(
        items=texts,
        system_prompt="Classify the sentiment as positive, negative, or neutral. Respond with just the classification.",
        model="claude-haiku-3-5-20241022",
        max_tokens=10,
        output_path="sentiment_results.json",
    )
```

---

## Cost Optimization Tips

1. **Choose the right model** - Use Haiku for simple tasks (classification, extraction), Sonnet for moderate tasks, Opus only when quality demands it
2. **Set appropriate max_tokens** - Don't set 4096 when you expect 10-token responses; lower values reduce cost
3. **Batch similar requests** - Group by type so you can use the cheapest appropriate model for each group
4. **Use system prompts efficiently** - A well-crafted system prompt can reduce per-request content and improve consistency
5. **Use prompt caching** - When many requests share the same system prompt or context, prompt caching can further reduce costs within batches
6. **Monitor token usage** - Track input/output tokens in results to identify optimization opportunities
7. **Filter before batching** - Pre-filter items that don't need processing to reduce batch size
