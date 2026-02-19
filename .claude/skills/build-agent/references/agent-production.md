# Production Safeguards for Agentic Systems

Essential safeguards every production agent must implement. These protect against runaway costs, infinite loops, silent failures, and unintended side effects.

---

## Cost Controls

### Token Tracking

Track cumulative token usage across all iterations:

```python
class CostTracker:
    def __init__(self, max_input_tokens=500_000, max_output_tokens=100_000, max_cost_usd=5.0):
        self.total_input_tokens = 0
        self.total_output_tokens = 0
        self.max_input_tokens = max_input_tokens
        self.max_output_tokens = max_output_tokens
        self.max_cost_usd = max_cost_usd
        self.iteration_history = []

    def track(self, response) -> bool:
        """Track tokens from a response. Returns False if budget exceeded."""
        input_tokens = response.usage.input_tokens
        output_tokens = response.usage.output_tokens
        self.total_input_tokens += input_tokens
        self.total_output_tokens += output_tokens
        self.iteration_history.append({
            "input_tokens": input_tokens,
            "output_tokens": output_tokens,
            "cumulative_input": self.total_input_tokens,
            "cumulative_output": self.total_output_tokens
        })
        return not self.is_over_budget()

    def is_over_budget(self) -> bool:
        if self.total_input_tokens > self.max_input_tokens:
            return True
        if self.total_output_tokens > self.max_output_tokens:
            return True
        if self.estimated_cost() > self.max_cost_usd:
            return True
        return False

    def estimated_cost(self) -> float:
        """Estimate cost based on Claude Sonnet pricing. Adjust for your model."""
        input_cost = (self.total_input_tokens / 1_000_000) * 3.0   # $3/MTok input
        output_cost = (self.total_output_tokens / 1_000_000) * 15.0  # $15/MTok output
        return input_cost + output_cost

    def summary(self) -> dict:
        return {
            "total_input_tokens": self.total_input_tokens,
            "total_output_tokens": self.total_output_tokens,
            "estimated_cost_usd": round(self.estimated_cost(), 4),
            "iterations": len(self.iteration_history)
        }
```

### Model Selection for Cost Efficiency

Use cheaper models for simpler steps:

| Task Type | Recommended Model | Relative Cost |
|-----------|------------------|---------------|
| Classification/routing | claude-haiku-4-5 | Low |
| Validation gates | claude-haiku-4-5 | Low |
| Standard generation | claude-sonnet-4-6 | Medium |
| Complex reasoning | claude-sonnet-4-6 | Medium |
| Critical decisions | claude-opus-4-6 | High |

---

## Iteration Limits

### Setting Appropriate Limits

```python
# Simple tool-use agents (weather lookup, calculator)
MAX_ITERATIONS = 10

# Moderate agents (research, data processing)
MAX_ITERATIONS = 25

# Complex agents (coding, multi-step analysis)
MAX_ITERATIONS = 50
```

### Graceful Degradation

When hitting the iteration limit, return the best result so far rather than failing:

```python
def run_agent(user_message, max_iterations=10):
    best_result = None
    messages = [{"role": "user", "content": user_message}]

    for i in range(max_iterations):
        response = client.messages.create(...)

        # Save any text response as the best result so far
        text = extract_text(response)
        if text:
            best_result = text

        if response.stop_reason == "end_turn":
            return best_result

        # ... handle tool_use ...

    # Return best effort with a warning
    warning = f"\n\n[WARNING: Agent reached {max_iterations} iteration limit. Response may be incomplete.]"
    return (best_result or "No result generated") + warning
```

---

## Timeout Handling

### Per-Request Timeout

```python
import anthropic

client = anthropic.Anthropic(
    timeout=60.0  # 60 second timeout per API request
)
```

### Total Agent Timeout

```python
import asyncio
import time

class AgentTimeout:
    def __init__(self, total_timeout_seconds=300):
        self.start_time = time.time()
        self.total_timeout = total_timeout_seconds

    def check(self):
        elapsed = time.time() - self.start_time
        if elapsed > self.total_timeout:
            raise TimeoutError(
                f"Agent exceeded total timeout of {self.total_timeout}s "
                f"(elapsed: {elapsed:.1f}s)"
            )

    @property
    def remaining(self):
        return max(0, self.total_timeout - (time.time() - self.start_time))
```

### Usage in Agent Loop

```python
def run_agent(user_message, max_iterations=10, timeout_seconds=300):
    timer = AgentTimeout(timeout_seconds)
    messages = [{"role": "user", "content": user_message}]

    for i in range(max_iterations):
        timer.check()  # Raises TimeoutError if exceeded

        try:
            response = client.messages.create(
                model=MODEL,
                max_tokens=4096,
                tools=tools,
                messages=messages,
                timeout=min(60.0, timer.remaining)  # Per-request timeout
            )
        except TimeoutError:
            return "Agent timed out. Returning partial results."

        # ... rest of loop ...
```

---

## Human-in-the-Loop

### Defining High-Stakes Actions

Identify which tools require human approval before execution:

```python
HIGH_STAKES_TOOLS = {
    "delete_file",
    "send_email",
    "execute_payment",
    "modify_database",
    "deploy_code",
    "run_shell_command"
}

def execute_tool_with_approval(tool_name, tool_input):
    if tool_name in HIGH_STAKES_TOOLS:
        print(f"\n{'='*50}")
        print(f"APPROVAL REQUIRED: {tool_name}")
        print(f"Input: {json.dumps(tool_input, indent=2)}")
        print(f"{'='*50}")

        approval = input("Approve? (yes/no): ").strip().lower()
        if approval != "yes":
            return json.dumps({"error": "Action rejected by user", "tool": tool_name})

    return execute_tool(tool_name, tool_input)
```

### Approval Patterns

1. **Pre-execution approval**: Pause before executing the tool. Best for destructive actions.
2. **Post-draft review**: Let the agent generate a draft, then review before finalizing. Best for content generation.
3. **Escalation on uncertainty**: Agent flags when confidence is low. Best for ambiguous situations.

```python
# Escalation pattern
def execute_with_confidence_check(tool_name, tool_input, agent_context):
    """Escalate to human if the agent expresses uncertainty."""
    if any(phrase in agent_context.lower() for phrase in [
        "i'm not sure", "unclear", "ambiguous", "might be wrong", "uncertain"
    ]):
        print(f"Agent expressed uncertainty. Human review needed.")
        print(f"Context: {agent_context}")
        approval = input("Proceed anyway? (yes/no): ")
        if approval.strip().lower() != "yes":
            return json.dumps({"error": "Escalated to human due to uncertainty"})

    return execute_tool(tool_name, tool_input)
```

---

## Observability

### Structured Logging

Log every significant event in JSON format for easy parsing and analysis:

```python
import json
import time
import logging
from datetime import datetime, timezone

logger = logging.getLogger("agent")
logger.setLevel(logging.INFO)

handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter("%(message)s"))
logger.addHandler(handler)

class AgentLogger:
    def __init__(self, agent_id: str):
        self.agent_id = agent_id
        self.run_id = str(time.time_ns())

    def _log(self, event_type: str, data: dict):
        entry = {
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "agent_id": self.agent_id,
            "run_id": self.run_id,
            "event": event_type,
            **data
        }
        logger.info(json.dumps(entry))

    def log_llm_call(self, model, messages_count, response, duration_ms):
        self._log("llm_call", {
            "model": model,
            "messages_count": messages_count,
            "stop_reason": response.stop_reason,
            "input_tokens": response.usage.input_tokens,
            "output_tokens": response.usage.output_tokens,
            "duration_ms": round(duration_ms, 2)
        })

    def log_tool_call(self, tool_name, tool_input, result, duration_ms):
        self._log("tool_call", {
            "tool_name": tool_name,
            "tool_input": tool_input,
            "result_length": len(str(result)),
            "duration_ms": round(duration_ms, 2)
        })

    def log_iteration(self, iteration, state):
        self._log("iteration", {
            "iteration": iteration,
            "state": state
        })

    def log_completion(self, total_iterations, total_tokens, final_status):
        self._log("agent_complete", {
            "total_iterations": total_iterations,
            "total_tokens": total_tokens,
            "status": final_status
        })
```

### Using the Logger in the Agent Loop

```python
def run_agent(user_message, max_iterations=10):
    agent_logger = AgentLogger("my-agent")
    messages = [{"role": "user", "content": user_message}]

    for i in range(max_iterations):
        agent_logger.log_iteration(i + 1, "starting")

        start = time.time()
        response = client.messages.create(...)
        duration = (time.time() - start) * 1000

        agent_logger.log_llm_call(MODEL, len(messages), response, duration)

        if response.stop_reason == "tool_use":
            for block in response.content:
                if block.type == "tool_use":
                    tool_start = time.time()
                    result = execute_tool(block.name, block.input)
                    tool_duration = (time.time() - tool_start) * 1000
                    agent_logger.log_tool_call(block.name, block.input, result, tool_duration)

        # ... rest of loop ...

    agent_logger.log_completion(i + 1, cost_tracker.total_input_tokens + cost_tracker.total_output_tokens, "success")
```

---

## Error Recovery

### Retry with Exponential Backoff

```python
import time
import anthropic

RETRYABLE_STATUS_CODES = {429, 500, 529}

def call_with_retry(client, max_retries=3, **kwargs):
    """Make an API call with exponential backoff retry."""
    for attempt in range(max_retries + 1):
        try:
            return client.messages.create(**kwargs)
        except anthropic.RateLimitError:
            if attempt == max_retries:
                raise
            wait = 2 ** attempt * 1.0  # 1s, 2s, 4s
            print(f"Rate limited. Retrying in {wait}s (attempt {attempt + 1}/{max_retries})")
            time.sleep(wait)
        except anthropic.InternalServerError:
            if attempt == max_retries:
                raise
            wait = 2 ** attempt * 2.0  # 2s, 4s, 8s
            print(f"Server error. Retrying in {wait}s (attempt {attempt + 1}/{max_retries})")
            time.sleep(wait)
        except anthropic.BadRequestError:
            raise  # Do not retry client errors
        except anthropic.AuthenticationError:
            raise  # Do not retry auth errors
```

### Checkpoint and Resume

For long-running agents, save state periodically:

```python
import json

class CheckpointManager:
    def __init__(self, checkpoint_path="agent_checkpoint.json"):
        self.path = checkpoint_path

    def save(self, messages, iteration, metadata=None):
        """Save agent state to disk."""
        checkpoint = {
            "messages": self._serialize_messages(messages),
            "iteration": iteration,
            "metadata": metadata or {},
            "timestamp": datetime.now(timezone.utc).isoformat()
        }
        with open(self.path, "w") as f:
            json.dump(checkpoint, f, indent=2, default=str)

    def load(self):
        """Load agent state from disk."""
        try:
            with open(self.path) as f:
                return json.load(f)
        except FileNotFoundError:
            return None

    def _serialize_messages(self, messages):
        """Convert messages to serializable format."""
        serialized = []
        for msg in messages:
            if isinstance(msg.get("content"), list):
                # Handle content blocks (tool_use, tool_result)
                serialized.append({
                    "role": msg["role"],
                    "content": [self._serialize_block(b) for b in msg["content"]]
                })
            else:
                serialized.append(msg)
        return serialized

    def _serialize_block(self, block):
        """Convert a content block to a dict."""
        if hasattr(block, "__dict__"):
            return {k: v for k, v in block.__dict__.items() if not k.startswith("_")}
        return block
```

### Partial Results on Failure

Always try to return something useful, even on failure:

```python
def run_agent_with_recovery(user_message, max_iterations=10):
    partial_results = []
    messages = [{"role": "user", "content": user_message}]

    try:
        for i in range(max_iterations):
            response = client.messages.create(...)
            text = extract_text(response)
            if text:
                partial_results.append(text)

            if response.stop_reason == "end_turn":
                return text  # Success

            # ... handle tool_use ...

    except Exception as e:
        error_msg = f"\n\n[Agent encountered an error: {str(e)}]"
        if partial_results:
            return partial_results[-1] + error_msg
        return f"Agent failed before producing results: {str(e)}"

    # Max iterations reached
    if partial_results:
        return partial_results[-1] + "\n\n[Max iterations reached]"
    return "No results generated within iteration limit."
```
