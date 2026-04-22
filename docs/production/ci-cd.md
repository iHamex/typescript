# CI/CD

Continuous Integration and Continuous Deployment automate testing and deployment on every push. This chapter covers GitHub Actions, GitLab CI, automated testing, and deployment pipelines with complete runnable examples.

## Overview

**CI** runs tests, linting, and type-checking on every commit. **CD** deploys passing builds to staging or production. **GitHub Actions** and **GitLab CI** are popular CI/CD platforms. Pipelines typically: install deps → lint → type-check → test → build → deploy. Failed steps block deployment.

## What You Will Learn

- **GitHub Actions** — Workflows, jobs, caching, and deployment
- **GitLab CI** — Pipelines, stages, and artifacts
- **Automated testing** — Run tests in CI, coverage reports
- **Deployment** — Deploy to Vercel, Docker registry, or cloud platforms

## Prerequisites

You should understand npm/pnpm, TypeScript, and Git. Familiarity with Jest or Vitest helps. Basic knowledge of Docker and cloud platforms is useful.

---

!!! abstract "CI/CD Best Practices"
    Run typecheck and lint before tests. Cache dependencies. Use secrets for tokens. Deploy only from main after tests pass.

## GitHub Actions

### Concept (The "What")

**GitHub Actions** runs workflows defined in `.github/workflows/*.yml`. A workflow has jobs; each job runs steps (commands) in a fresh runner (Ubuntu, Windows, macOS). You can cache dependencies, run tests, build artifacts, and deploy. Workflows trigger on push, pull_request, or schedule.

### Context (The "Why")

Manual testing and deployment don't scale. CI catches bugs before merge. CD ships changes quickly and consistently. GitHub Actions is built into GitHub; no separate service to configure. Free for public repos; generous free tier for private.

| Trigger | Use Case |
|---------|----------|
| `push` | Run on every push |
| `pull_request` | Run on PR; block merge if fail |
| `workflow_dispatch` | Manual trigger |

=== "The Code"

    ```yaml
    # .github/workflows/ci.yml
    name: CI

    on:
      push:
        branches: [main, develop]
      pull_request:
        branches: [main, develop]

    jobs:
      test:
        runs-on: ubuntu-latest

        steps:
          - uses: actions/checkout@v4

          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: '20'
              cache: 'npm'

          - name: Install dependencies
            run: npm ci

          - name: Type check
            run: npm run typecheck

          - name: Lint
            run: npm run lint

          - name: Test
            run: npm run test

          - name: Build
            run: npm run build
    ```

=== "The Explanation"

    - **`runs-on: ubuntu-latest`** — Runner OS.
    - **`actions/checkout@v4`** — Clone repo.
    - **`actions/setup-node@v4`** — Install Node; `cache: 'npm'` caches `node_modules`.
    - **`npm ci`** — Clean install from lockfile; reproducible.
    - **`npm run typecheck`** — Typically `tsc --noEmit`.

=== "The Terminal Output"

    ```bash
    # On push to main or develop
    Run actions/checkout@v4
    Run actions/setup-node@v4
    Run npm ci
    Run npm run typecheck
    # ✓ Type check passed
    Run npm run lint
    # ✓ Lint passed
    Run npm run test
    # ✓ 42 tests passed
    Run npm run build
    # ✓ Build complete
    ```

---

## GitHub Actions: Caching and Matrix

### Concept (The "What")

**Caching** stores `node_modules` or other build artifacts between runs. **Matrix** runs the same job across multiple Node versions or OSes. Caching speeds up CI; matrix ensures compatibility.

=== "The Code"

    ```yaml
    # .github/workflows/ci.yml
    jobs:
      test:
        runs-on: ubuntu-latest
        strategy:
          matrix:
            node: ['18', '20', '22']

        steps:
          - uses: actions/checkout@v4

          - name: Setup Node.js ${{ matrix.node }}
            uses: actions/setup-node@v4
            with:
              node-version: ${{ matrix.node }}
              cache: 'npm'

          - name: Install and test
            run: |
              npm ci
              npm run test
    ```

=== "The Explanation"

    - **`matrix.node`** — Creates 3 jobs: Node 18, 20, 22.
    - **`${{ matrix.node }}`** — Interpolation in step.
    - **`cache: 'npm'`** — Caches based on lockfile hash; shared across matrix jobs when possible.

=== "The Terminal Output"

    ```bash
    # Matrix runs 3 jobs in parallel
    test (18) - Node 18
    test (20) - Node 20
    test (22) - Node 22
    # All 3 must pass for workflow to succeed
    ```

---

## GitHub Actions: Deployment

### Concept (The "What")

**Deployment** steps run after tests pass. You might: build a Docker image and push to a registry, deploy to Vercel/Railway/Fly, or rsync to a server. Use **secrets** for tokens and keys; never commit them.

=== "The Code"

    ```yaml
    # .github/workflows/deploy.yml
    name: Deploy

    on:
      push:
        branches: [main]

    jobs:
      deploy:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4

          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: '20'
              cache: 'npm'

          - name: Install and build
            run: |
              npm ci
              npm run build

          - name: Deploy to Fly.io
            uses: superfly/flyctl-actions@1.3
            with:
              args: 'deploy --remote-only'
            env:
              FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
    ```

=== "The Explanation"

    - **`on: push: branches: [main]`** — Deploy only on main.
    - **`secrets.FLY_API_TOKEN`** — Stored in repo Settings → Secrets.
    - **`flyctl-actions`** — Community action for Fly.io deploy.
    - **`--remote-only`** — Build on Fly's servers; faster.

=== "The Terminal Output"

    ```bash
    # On push to main
    Run deploy job
    Build complete
    Deploy to Fly.io
    # => Deploying... v0 deployed successfully
    ```

---

## GitLab CI

### Concept (The "What")

**GitLab CI** uses `.gitlab-ci.yml` in the repo root. Pipelines have **stages** (e.g., test, build, deploy). Jobs in the same stage run in parallel; next stage runs only if previous succeeds. GitLab provides shared runners; you can use your own.

### Context (The "Why")

GitLab CI is integrated with GitLab. Same UI for code, issues, and pipelines. Good for teams already on GitLab. Similar concepts to GitHub Actions: jobs, caching, artifacts, secrets.

=== "The Code"

    ```yaml
    # .gitlab-ci.yml
    stages:
      - test
      - build
      - deploy

    variables:
      NODE_VERSION: '20'

    cache:
      key: ${CI_COMMIT_REF_SLUG}
      paths:
        - node_modules/

    test:
      stage: test
      image: node:${NODE_VERSION}-alpine
      script:
        - npm ci
        - npm run typecheck
        - npm run lint
        - npm run test
      only:
        - main
        - develop
        - merge_requests

    build:
      stage: build
      image: node:${NODE_VERSION}-alpine
      script:
        - npm ci
        - npm run build
      artifacts:
        paths:
          - dist/
      only:
        - main

    deploy:
      stage: deploy
      image: alpine:latest
      script:
        - apk add --no-cache openssh-client rsync
        - eval $(ssh-agent -s)
        - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
        - mkdir -p ~/.ssh
        - chmod 700 ~/.ssh
        - rsync -avz --delete dist/ user@server:/opt/app/
      only:
        - main
    ```

=== "The Explanation"

    - **`stages`** — Order: test → build → deploy.
    - **`cache`** — Caches `node_modules`; key by branch.
    - **`artifacts`** — `dist/` passed to deploy job.
    - **`only: main`** — Deploy only on main branch.
    - **`$SSH_PRIVATE_KEY`** — GitLab CI/CD variable (masked).

=== "The Terminal Output"

    ```bash
    # Pipeline stages
    test: ... passed
    build: ... passed
    deploy: ... passed
    # Pipeline #123 passed in 2m 34s
    ```

---

## Automated Testing in CI

### Concept (The "What")

**Automated testing** runs your test suite in CI on every push. **Coverage reports** show which code is tested. You can fail the build if coverage drops below a threshold. Upload coverage to Codecov or Coveralls for PR comments.

### Context (The "Why")

Tests in CI prevent regressions. Coverage metrics encourage maintaining tests. Failing the build on low coverage (or on test failure) blocks bad merges.

=== "The Code"

    ```json
    // package.json
    {
      "scripts": {
        "test": "vitest run",
        "test:coverage": "vitest run --coverage"
      },
      "devDependencies": {
        "vitest": "^2.0.0",
        "@vitest/coverage-v8": "^2.0.0"
      }
    }
    ```

    ```typescript
    // vitest.config.ts
    import { defineConfig } from 'vitest/config';
    import tsconfigPaths from 'vite-tsconfig-paths';

    const coverageThresholds = {
      lines: 80,
      functions: 80,
      branches: 80,
    } satisfies Record<string, number>;

    export default defineConfig({
      plugins: [tsconfigPaths()],
      test: {
        coverage: {
          provider: 'v8',
          reporter: ['text', 'json', 'html'],
          thresholds: coverageThresholds,
        },
      },
    });
    ```

    ```yaml
    # .github/workflows/ci.yml - add coverage step
    - name: Test with coverage
      run: npm run test:coverage

    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v4
      with:
        token: ${{ secrets.CODECOV_TOKEN }}
        files: ./coverage/coverage-final.json
    ```

=== "The Explanation"

    - **`--coverage`** — Vitest generates coverage with v8.
    - **`thresholds`** — Fail if below 80% lines/functions/branches.
    - **`codecov-action`** — Uploads to Codecov; comment on PRs with diff.
    - **`CODECOV_TOKEN`** — From codecov.io; store in GitHub Secrets.

=== "The Terminal Output"

    ```bash
    npm run test:coverage
    # ✓ 42 tests passed
    # Coverage: 85% (threshold: 80%)
    # Coverage report written to coverage/
    ```

---

## Complete Runnable Example: Full CI/CD Pipeline

!!! note "Secrets Required"
    Add `VERCEL_TOKEN`, `VERCEL_ORG_ID`, and `VERCEL_PROJECT_ID` to GitHub Secrets before deploying.

=== "The Code"

    ```yaml
    # .github/workflows/ci-cd.yml
    name: CI/CD

    on:
      push:
        branches: [main]
      pull_request:
        branches: [main]

    env:
      NODE_VERSION: '20'

    jobs:
      ci:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4

          - uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'

          - run: npm ci
          - run: npm run typecheck
          - run: npm run lint
          - run: npm run test

      cd:
        needs: ci
        runs-on: ubuntu-latest
        if: github.ref == 'refs/heads/main' && github.event_name == 'push'
        steps:
          - uses: actions/checkout@v4

          - uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'

          - run: npm ci
          - run: npm run build

          - name: Deploy to Vercel
            uses: amondnet/vercel-action@v25
            with:
              vercel-token: ${{ secrets.VERCEL_TOKEN }}
              vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
              vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
              working-directory: ./
    ```

=== "The Explanation"

    - **`needs: ci`** — CD runs only if CI passes.
    - **`if: github.ref == 'refs/heads/main'`** — Deploy only on main push.
    - **`vercel-action`** — Deploys to Vercel; needs token and project IDs.
    - **Secrets** — Set in repo Settings → Secrets and variables → Actions.

=== "The Terminal Output"

    ```bash
    # On push to main
    ci job: typecheck, lint, test - all passed
    cd job: build, deploy to Vercel
    # => Production: https://my-app.vercel.app
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| **GitHub Actions** | `.github/workflows/*.yml`, `runs-on`, `steps`, `secrets` |
| **GitLab CI** | `.gitlab-ci.yml`, `stages`, `cache`, `artifacts` |
| **Testing** | `npm ci`, `npm run test`, coverage thresholds |
| **Deployment** | Build → deploy; use platform-specific actions |

!!! tip "Cache Dependencies"
    Use `cache: 'npm'` (GitHub) or `cache: paths: [node_modules]` (GitLab) to speed up CI. Saves minutes per run.

!!! abstract "Fail Fast"
    Run typecheck and lint before tests. If they fail, skip expensive test runs. Order steps by speed and cost.
