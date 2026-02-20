---
name: docker-builder
description: Generates Dockerfiles, docker-compose configs, and .dockerignore for any project. Creates optimized multi-stage builds with proper caching, security hardening, and dev/prod variants. Use when user says "create Dockerfile", "dockerize this", "docker-compose", "containerize", "add Docker support", or "build container".
disable-model-invocation: true
---

# Docker Builder

Generate Docker configurations tailored to the project.

## Step 1: Detect Project

Scan the project root:

1. Identify language/framework from config files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `Gemfile`, `composer.json`)
2. Read the config to determine:
   - Runtime version (Node 20, Python 3.12, Go 1.22, etc.)
   - Package manager and install command
   - Build command and output directory
   - Entry point / start command
3. Check for existing Docker files: `Dockerfile`, `docker-compose.yml`, `.dockerignore`
4. Identify services the app depends on (databases, caches, queues) by checking for:
   - Database drivers in dependencies (pg, mysql2, pymongo, prisma, sqlalchemy)
   - Cache clients (redis, memcached)
   - Message queues (amqplib, bullmq, celery)

## Step 2: Ask User Preferences

Use AskUserQuestion to confirm:

1. **What to generate**: Dockerfile only, docker-compose only, or both
2. **Environment**: Development, production, or both (separate files)
3. **Services**: Confirm detected dependencies, ask about additional services (Postgres, Redis, etc.)

## Step 3: Generate Dockerfile

Create an optimized Dockerfile using patterns from `references/docker-patterns.md`.

Apply these principles:
- **Multi-stage builds** - Separate build and runtime stages to minimize image size
- **Layer caching** - Copy dependency files first, install, then copy source
- **Non-root user** - Run as non-root in production
- **Minimal base images** - Use `-slim` or `-alpine` variants
- **Health checks** - Add HEALTHCHECK instruction
- **.dockerignore** - Always generate alongside Dockerfile

For production Dockerfile, write to `Dockerfile`.
For dev Dockerfile, write to `Dockerfile.dev` (includes hot-reload, debug tools).

## Step 4: Generate docker-compose (if requested)

Create `docker-compose.yml` with:

- **App service** - Build from Dockerfile, port mapping, volume mounts
- **Database** - Postgres, MySQL, MongoDB, etc. with named volumes for persistence
- **Cache** - Redis, Memcached if detected
- **Environment variables** - Use `.env` file reference, list required vars
- **Networks** - Named network for service communication
- **Health checks** - Depends_on with health check conditions

For development compose, include:
- Volume mounts for hot-reload (source code bind mount)
- Debug ports exposed
- Development environment variables

## Step 5: Generate .dockerignore

Always create `.dockerignore` alongside Dockerfile:

```
node_modules/
.git/
.env*
*.md
.vscode/
.idea/
coverage/
dist/
__pycache__/
*.pyc
target/
```

Tailor to the detected language/framework.

## Step 6: Report

Print a summary of generated files. Suggest the user:
1. Review the configs and adjust ports/versions as needed
2. Create a `.env` file with required environment variables (list them)
3. Test with `docker build -t app .` or `docker compose up`

For language-specific Dockerfile templates, see `references/docker-patterns.md`.
