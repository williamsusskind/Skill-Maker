# Project Structure Conventions by Ecosystem

## Node.js / TypeScript

```
project/
├── src/              # Source code
│   ├── index.ts      # Entry point
│   ├── routes/       # API routes
│   ├── services/     # Business logic
│   ├── models/       # Data models
│   ├── middleware/    # Express/Koa middleware
│   ├── utils/        # Utility functions
│   └── types/        # TypeScript type definitions
├── tests/            # Test files (or __tests__/ for Jest)
├── docs/             # Documentation
├── scripts/          # Build/deploy scripts
├── public/           # Static assets (web projects)
├── dist/             # Build output (gitignored)
├── node_modules/     # Dependencies (gitignored)
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

**Key rules:**
- `dist/` and `node_modules/` must be in `.gitignore`
- Tests should mirror `src/` structure (e.g., `tests/services/` for `src/services/`)
- Use `index.ts` barrel files for clean exports from directories
- Config files belong in project root, not in subdirectories
- Prefer `src/` over flat root for source code when project has more than a few files
- `public/` or `static/` for web assets, never inside `src/`

**Framework-specific overrides:**
- **Next.js:** `app/` or `pages/` instead of `src/routes/`, `public/` for static files
- **Remix:** `app/routes/` for file-based routing
- **NestJS:** Module-based structure with `*.module.ts`, `*.controller.ts`, `*.service.ts`
- **Express:** `src/routes/`, `src/middleware/`, `src/controllers/`

---

## Python

```
project/
├── src/project_name/ # Source package (or just project_name/)
│   ├── __init__.py
│   ├── main.py
│   ├── models/
│   ├── services/
│   └── utils/
├── tests/
│   ├── __init__.py
│   ├── test_main.py
│   └── conftest.py
├── docs/
├── scripts/
├── pyproject.toml    # Modern Python packaging
├── requirements.txt  # or managed by pyproject.toml
├── .gitignore
└── README.md
```

**Key rules:**
- Use `snake_case` for all directories and files
- Every package directory needs `__init__.py`
- Use `src/` layout for installable/distributable packages
- `conftest.py` in tests root for shared fixtures
- `__pycache__/`, `*.pyc`, `.eggs/`, `*.egg-info/` in `.gitignore`
- Virtual environments (`venv/`, `.venv/`, `env/`) in `.gitignore`

**Framework-specific overrides:**
- **Django:** `manage.py` at root, apps as subdirectories with `models.py`, `views.py`, `urls.py`
- **Flask:** `app/` or package name with `__init__.py` as app factory
- **FastAPI:** `app/` with `main.py`, `routers/`, `schemas/`, `crud/`

---

## Go

```
project/
├── cmd/              # Main applications
│   └── myapp/
│       └── main.go
├── internal/         # Private packages
├── pkg/              # Public packages
├── api/              # API definitions (OpenAPI, protobuf)
├── web/              # Web assets
├── configs/          # Configuration files
├── scripts/
├── go.mod
├── go.sum
└── README.md
```

**Key rules:**
- `cmd/` for each binary entry point, each in its own subdirectory
- `internal/` for packages that should not be imported externally (enforced by Go compiler)
- `pkg/` for packages safe for external import (optional, some projects skip this)
- Flat package structure preferred over deep nesting
- Package name should match directory name
- No `src/` directory (Go convention differs from other languages)
- `vendor/` in `.gitignore` unless vendoring is intentional

---

## Rust

```
project/
├── src/
│   ├── main.rs       # Binary entry
│   ├── lib.rs        # Library entry
│   └── modules/
├── tests/            # Integration tests
├── benches/          # Benchmarks
├── examples/
├── Cargo.toml
└── README.md
```

**Key rules:**
- `src/main.rs` required for binary crates, `src/lib.rs` for library crates
- `tests/` for integration tests only; unit tests go inline with `#[cfg(test)]`
- `benches/` for criterion benchmarks
- `examples/` for runnable example programs
- `target/` in `.gitignore` (build output)
- Modules declared in `lib.rs` or `main.rs`, files match module names

---

## Java (Maven)

```
project/
├── src/
│   ├── main/
│   │   ├── java/com/company/project/
│   │   └── resources/
│   └── test/
│       ├── java/com/company/project/
│       └── resources/
├── pom.xml
└── README.md
```

**Key rules:**
- Maven Standard Directory Layout is nearly universal
- Package structure must match directory structure
- Test files mirror source structure under `src/test/`
- Resources go in `src/main/resources/` and `src/test/resources/`
- `target/` in `.gitignore` (build output)

**Gradle variant:**
- Same directory structure as Maven
- `build.gradle` or `build.gradle.kts` instead of `pom.xml`
- `build/` instead of `target/` for output
- `settings.gradle` for multi-project builds

---

## Monorepo Patterns

```
monorepo/
├── packages/         # or apps/ + libs/
│   ├── package-a/
│   │   ├── src/
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── package-b/
│       ├── src/
│       ├── package.json
│       └── tsconfig.json
├── tools/            # Shared build tools
├── package.json      # Workspace root
├── turbo.json        # or nx.json, lerna.json
└── README.md
```

**Key rules:**
- Root `package.json` defines workspaces
- Each package has its own `package.json` and config
- Shared configs can be in root or a dedicated `configs/` package
- Use `apps/` for deployable applications and `packages/` or `libs/` for shared libraries
- Lock file only at root, never in individual packages

---

## Common Anti-Patterns to Flag

| Anti-Pattern | Why It Is Bad | Fix |
|-------------|---------------|-----|
| Flat root with 50+ files | Hard to navigate, no organization | Group into `src/`, `tests/`, `docs/` |
| Tests mixed with source | Unclear what is production code | Move tests to `tests/` or `__tests__/` |
| Build artifacts committed | Bloats repo, causes merge conflicts | Add to `.gitignore`, remove from tracking |
| `node_modules/` committed | Massive repo size, version conflicts | Add to `.gitignore`, use lock file |
| Multiple unrelated projects in one dir | Confusing dependencies, builds | Split into separate repos or monorepo packages |
| Single files in deep directory chains | `a/b/c/d/file.ts` with nothing else | Flatten the structure |
| Config files in subdirectories | Tools expect them in root | Move to project root |
| Inconsistent naming conventions | Confusing, hard to find files | Standardize to ecosystem convention |
| `.env` files committed | Security risk | Add to `.gitignore`, use `.env.example` |
| Large binary files in repo | Bloats repo permanently | Use Git LFS or external storage |
