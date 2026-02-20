# CI/CD Pipeline Patterns

## Caching Strategies

### Node.js (GitHub Actions)
```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: 'npm'  # or 'yarn' or 'pnpm'
```

### Python (GitHub Actions)
```yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.12'
    cache: 'pip'
- run: pip install -r requirements.txt
```

### Rust (GitHub Actions)
```yaml
- uses: Swatinem/rust-cache@v2
```

### Go (GitHub Actions)
```yaml
- uses: actions/setup-go@v5
  with:
    go-version: '1.22'
    cache: true
```

### GitLab CI Caching
```yaml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .npm/
```

### Bitbucket Caching
```yaml
definitions:
  caches:
    node: node_modules
```

## Matrix Builds

### GitHub Actions
```yaml
strategy:
  matrix:
    node-version: [18, 20, 22]
    os: [ubuntu-latest, windows-latest]
  fail-fast: false
```

### GitLab CI
```yaml
.test:
  parallel:
    matrix:
      - NODE_VERSION: ['18', '20', '22']
```

## Concurrency Control

### GitHub Actions
```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### GitLab CI
```yaml
workflow:
  auto_cancel:
    on_new_commit: interruptible
```

## Monorepo Path Filters

### GitHub Actions
```yaml
on:
  pull_request:
    paths:
      - 'packages/api/**'
      - 'shared/**'
```

### GitLab CI
```yaml
rules:
  - changes:
      - packages/api/**
      - shared/**
```

## Common Deploy Targets

### Vercel (GitHub Actions)
```yaml
- uses: amondnet/vercel-action@v25
  with:
    vercel-token: ${{ secrets.VERCEL_TOKEN }}
    vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
    vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
    vercel-args: '--prod'
```

### Docker Build & Push (GitHub Actions)
```yaml
- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
- uses: docker/build-push-action@v5
  with:
    push: true
    tags: ghcr.io/${{ github.repository }}:latest
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

### AWS ECS (GitHub Actions)
```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: us-east-1
- uses: aws-actions/amazon-ecs-deploy-task-definition@v1
  with:
    task-definition: task-def.json
    service: my-service
    cluster: my-cluster
```

## Environment Protection (GitHub Actions)
```yaml
jobs:
  deploy:
    environment:
      name: production
      url: https://myapp.com
    runs-on: ubuntu-latest
```

## Artifact Upload (GitHub Actions)
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: coverage-report
    path: coverage/
    retention-days: 14
```

## Secrets Reference

Common secrets to configure per platform:
- `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` - Vercel deploys
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` - AWS deploys
- `DOCKER_USERNAME`, `DOCKER_PASSWORD` - Docker Hub
- `GITHUB_TOKEN` - Auto-provided in GitHub Actions for GHCR
- `NPM_TOKEN` - npm package publishing
- `CODECOV_TOKEN` - Code coverage reporting
