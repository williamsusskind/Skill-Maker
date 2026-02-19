# Subagent Configuration Reference

## Built-in Agent Types

### general-purpose
Full tool access. Good for complex tasks that need reading, writing, searching, and running commands.
- Tools: All tools available
- Use when: The agent needs to do many different things

### Explore
Read-only exploration agent. Cannot modify files or run arbitrary commands.
- Tools: Glob, Grep, Read, WebFetch, WebSearch
- Use when: Research, code analysis, documentation reading, investigation

### Plan
Architecture and planning agent. Can read everything but cannot write.
- Tools: All read tools (Glob, Grep, Read, WebFetch, WebSearch), no Write/Edit/Bash
- Use when: Designing systems, creating implementation plans, architecture review

### Bash
Command execution only. For build, test, and deployment tasks.
- Tools: Bash only
- Use when: Running builds, tests, scripts, or shell commands

### Custom
Any name you choose. Define capabilities entirely through allowed-tools and instructions.
- Tools: Whatever you specify in allowed-tools
- Use when: Specialized agents with specific tool combinations

---

## Frontmatter Fields

### Required fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Kebab-case identifier. Must match the folder name exactly. |
| `description` | string | WHAT the agent does + WHEN to use it + trigger phrases. Max 1024 chars. |

### Context and isolation

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `context` | string | inline | `fork` creates isolated context. `inline` shares parent context. |

**context: fork** (recommended for subagents):
- Creates a fresh context with only the skill content
- The agent does NOT see the parent conversation
- Results are returned as a summary to the parent
- Prevents context pollution and keeps the parent conversation clean
- Essential for agents that do heavy reading or research

**context: inline**:
- Agent runs in the same context as the parent
- Sees the full conversation history
- Useful when the agent needs parent context (rare for subagents)

### Agent type and model

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `agent` | string | none | Agent type: general-purpose, Explore, Plan, Bash, or custom name |
| `model` | string | (inherited) | Override model: haiku, sonnet, opus |

### Tool restrictions

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `allowed-tools` | string | all | Comma-separated tool whitelist |
| `allowed-bash-commands` | string | all | Specific bash command patterns |

**allowed-tools examples:**
```yaml
allowed-tools: Read, Grep, Glob                    # Read-only
allowed-tools: Read, Grep, Glob, Write, Edit        # Read-write, no bash
allowed-tools: Read, Grep, Glob, Bash               # Read + bash
allowed-tools: Read, Grep, Glob, Bash(python *)     # Read + python only
```

**allowed-bash-commands examples:**
```yaml
allowed-bash-commands: git *, npm test *, npm run *   # Git and npm only
allowed-bash-commands: python *, pip install *         # Python only
allowed-bash-commands: docker *, kubectl *             # Container ops only
allowed-bash-commands: sqlite3 *, psql *               # Database queries only
```

Wildcard rules:
- `*` matches any arguments: `git *` matches `git status`, `git commit -m "msg"`, etc.
- Specific commands: `npm test` matches only `npm test` (no arguments)
- Multiple patterns: comma-separated list

### Invocation control

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `disable-model-invocation` | boolean | false | If true, only the user can invoke this skill (not Claude) |
| `argument-hint` | string | none | Hint shown in autocomplete for expected input |

---

## Scope Rules

### What subagents inherit:
- Project-level settings (.claude/settings.json)
- User-level settings (~/.claude/settings.json)
- Tool configurations (MCP servers, etc.)

### What subagents do NOT inherit:
- Parent conversation context (when `context: fork`)
- Parent's in-progress state
- Other skill invocation results

### Communication:
- Parent invokes subagent with arguments ($ARGUMENTS)
- Subagent runs independently
- Subagent results are returned as a summary to the parent
- Subagent can invoke other skills if it has tool access

---

## Model Selection Guidance

| Model | Speed | Cost | Best For |
|-------|-------|------|----------|
| haiku | Fastest | Lowest | Simple extraction, formatting, classification, data transformation |
| sonnet | Balanced | Medium | Code generation, analysis, most general tasks, balanced quality/speed |
| opus | Slowest | Highest | Complex reasoning, multi-step planning, nuanced judgment, debugging |

### When to use each:

**haiku:**
- Extracting data from structured documents
- Simple code transformations (rename variables, change formatting)
- Classifying items into categories
- Generating boilerplate code from templates
- Processing large volumes where cost matters

**sonnet (default, use when unsure):**
- Writing new code from specifications
- Analyzing code for bugs or improvements
- Generating documentation from code
- Most code review tasks
- General-purpose assistance

**opus:**
- Debugging complex, multi-file issues
- Architectural design decisions
- Security audit and vulnerability analysis
- Complex refactoring across many files
- Tasks requiring deep understanding of trade-offs
