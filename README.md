# Skill Maker

A collection of 27 reusable skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Anthropic's CLI tool. Includes a meta-skill (`create-skill`) that builds new skills from plain-language requirements.

## Usage

Clone this repo and run Claude Code from the project root. All skills are available as slash commands:

```
/create-skill       # Build a new skill from requirements
/api-scaffold       # Scaffold Anthropic API integration code
/build-agent        # Scaffold agentic AI architectures
/code-reviewer      # Structured code review
/test-generator     # Generate test cases
```

Run any skill by typing `/<skill-name>` in Claude Code.

## Skills

### API & SDK Integration
| Skill | Description |
|-------|-------------|
| `api-scaffold` | Anthropic API integration code (Python, TypeScript, Java, cURL) |
| `tool-builder` | API tool definitions with JSON schemas and tool_choice |
| `mcp-server-builder` | MCP server scaffolding (Python, TypeScript) |
| `batch-processor` | Batch API workflows at 50% cost reduction |
| `prompt-engineer` | Prompt crafting with 9 techniques + metaprompt |

### Agent Architecture
| Skill | Description |
|-------|-------------|
| `build-agent` | 5 agentic patterns (chaining, routing, orchestrator, evaluator, parallel) |
| `build-subagent` | Claude Code subagent configs with hooks and memory |
| `eval-builder` | Evaluation suites with test cases and graders |

### Development Workflow
| Skill | Description |
|-------|-------------|
| `code-reviewer` | Structured code review with security and performance checks |
| `debug-investigator` | Systematic debugging with root cause analysis |
| `test-generator` | Test case generation with framework detection |
| `refactor-planner` | Code smell detection and refactoring plans |
| `git-workflow` | Branch strategy, conventional commits, PR templates |
| `migration-planner` | Framework upgrades, API migrations, DB schema changes |
| `perf-optimizer` | Performance profiling and optimization |
| `ci-cd-builder` | CI/CD pipeline configs (GitHub Actions, GitLab CI, Bitbucket) |
| `docker-builder` | Dockerfiles, docker-compose, multi-stage builds |

### Project & Knowledge Management
| Skill | Description |
|-------|-------------|
| `project-organizer` | Project structure reorganization by ecosystem |
| `doc-generator` | Documentation from code (API docs, README, architecture) |
| `skill-linter` | Validates skills against format rules |
| `dep-auditor` | Dependency audit for vulnerabilities and licenses |
| `context-preserver` | Context management, memory files, CLAUDE.md optimization |
| `md-optimizer` | Markdown file creation and optimization |

### UI & Design
| Skill | Description |
|-------|-------------|
| `ui-builder` | Production UI generation from requirements |
| `ui-ux-auditor` | UI/UX and accessibility audit with fix plans |

### Meta
| Skill | Description |
|-------|-------------|
| `create-skill` | Builds new skills from user requirements |
| `export-skills` | Copy selected skills into other projects |

## Project Structure

```
.claude/skills/
├── <skill-name>/
│   ├── SKILL.md              # Skill definition
│   └── references/            # Optional detailed docs
│       └── *.md
```

## License

Private project.
