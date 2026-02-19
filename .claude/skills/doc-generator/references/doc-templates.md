# Documentation Templates

## API Documentation Template

Use this template when documenting a single file, module, or library.

```markdown
# Module Name

Brief description of what this module does and why it exists.

## Installation

(If applicable -- package install commands or import instructions)

## Quick Start

Minimal working example that demonstrates the core use case:

(code block with a complete, runnable example)

## API Reference

### `functionName(param1, param2)`

Description of what the function does in one or two sentences.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| param1 | string | Yes | What param1 does |
| param2 | number | No | What param2 does. Default: 10 |

**Returns:** `ReturnType` - Description of the return value.

**Example:**

(code block showing typical usage)

**Throws:**

- `ErrorType` - When and why this error occurs

---

### `ClassName`

Description of the class and its purpose.

#### Constructor

`new ClassName(options)`

| Name | Type | Required | Description |
|------|------|----------|-------------|
| options.field1 | string | Yes | Description |

#### Methods

##### `.methodName(param)`

Description of the method.

**Parameters:** (same table format)

**Returns:** `ReturnType` - Description

---

### Types

#### `TypeName`

(TypeScript interface or type definition in a code block)

| Property | Type | Description |
|----------|------|-------------|
| field1 | string | What this field represents |

## Error Handling

Common errors and how to handle them.

## Migration Guide

(If there were breaking changes from a previous version)
```

---

## README Template

Use this template when documenting a project as a whole.

```markdown
# Project Name

One-paragraph description of what this project does, who it is for, and the main problem it solves.

## Features

- Feature 1: brief description
- Feature 2: brief description
- Feature 3: brief description

## Getting Started

### Prerequisites

- Requirement 1 (with version if important)
- Requirement 2

### Installation

(Step-by-step installation commands)

### Usage

(Minimal example showing the most common use case)

## Configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| option1 | string | "default" | What it controls |

(Or link to a dedicated configuration document)

## Project Structure

(Annotated directory tree of the most important directories)

## Contributing

(Contribution guidelines -- or link to CONTRIBUTING.md)

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests
5. Submit a pull request

## License

(License name and link to LICENSE file)
```

---

## Architecture Document Template

Use this template for system design and architecture documentation.

```markdown
# Architecture Overview

## System Context

High-level description of the system, its purpose, and how it fits into the broader ecosystem. Mention key external systems it interacts with.

## Component Diagram

(ASCII diagram or structured description of major components and their relationships)

Component A --> Component B: description of interaction
Component B --> Component C: description of interaction

## Data Flow

How data moves through the system from input to output:

1. Request enters through (entry point)
2. (Processing step)
3. (Storage/retrieval step)
4. Response returned to (consumer)

## Key Design Decisions

| Decision | Rationale | Alternatives Considered |
|----------|-----------|------------------------|
| Choice 1 | Why this was chosen | What else was evaluated |
| Choice 2 | Why this was chosen | What else was evaluated |

## Directory Structure

(Annotated tree showing what each major directory contains)

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | React | UI rendering |
| API | Express | REST endpoints |
| Database | PostgreSQL | Persistent storage |
| Cache | Redis | Session and query caching |

## Security Considerations

(Authentication, authorization, data protection measures)

## Deployment

(How the system is built, tested, and deployed)
```

---

## Inline Documentation Conventions by Language

### Python (Google-style docstrings)

```python
def function_name(param1: str, param2: int = 10) -> ReturnType:
    """Brief description of the function.

    Longer description if needed, explaining behavior,
    edge cases, or important details.

    Args:
        param1: Description of param1.
        param2: Description of param2. Defaults to 10.

    Returns:
        Description of what is returned.

    Raises:
        ValueError: When param1 is empty.
        TypeError: When param2 is not an integer.

    Example:
        >>> result = function_name("hello", 5)
        >>> print(result)
    """
```

### TypeScript (TSDoc)

```typescript
/**
 * Brief description of the function.
 *
 * @param param1 - Description of param1
 * @param param2 - Description of param2
 * @returns Description of return value
 * @throws {ErrorType} When something goes wrong
 *
 * @example
 * ```ts
 * const result = functionName("hello", 5);
 * ```
 */
```

### Go (godoc)

```go
// FunctionName does something with the given parameters.
//
// It returns the result and an error if the operation fails.
// The param1 argument specifies the name to look up.
// If param2 is zero, the default timeout is used.
func FunctionName(param1 string, param2 int) (Result, error) {
```

### Rust (rustdoc)

```rust
/// Brief description of the function.
///
/// Longer description with details about behavior.
///
/// # Arguments
///
/// * `param1` - Description of param1
/// * `param2` - Description of param2
///
/// # Returns
///
/// Description of return value.
///
/// # Errors
///
/// Returns `ErrorType` when something fails.
///
/// # Examples
///
/// ```
/// let result = function_name("hello", 5);
/// assert_eq!(result, expected);
/// ```
pub fn function_name(param1: &str, param2: i32) -> Result<ReturnType, Error> {
```

### Java (Javadoc)

```java
/**
 * Brief description of the method.
 *
 * <p>Longer description with details about behavior.
 *
 * @param param1 description of param1
 * @param param2 description of param2
 * @return description of return value
 * @throws IllegalArgumentException if param1 is null
 * @see RelatedClass#relatedMethod
 */
```
