# Deployment

Deploying TypeScript applications requires containerization, process management, and platform-specific configuration. This chapter covers Docker, PM2, systemd, and cloud platforms (Vercel, Railway, Fly.io) with complete runnable examples.

## Overview

Production deployment involves packaging your app, running it reliably, and scaling when needed. **Docker** provides consistent environments across dev and prod. **PM2** keeps Node.js processes alive and restarts on crash. **systemd** offers OS-level service management. **Cloud platforms** abstract infrastructure with simple deploy workflows.

## What You Will Learn

- **Docker** — Multi-stage builds, minimal images, health checks
- **PM2** — Process management, clustering, and zero-downtime reload
- **systemd** — Service units for Node.js on Linux
- **Cloud platforms** — Vercel, Railway, Fly.io deployment workflows

## Prerequisites

You should understand Node.js, npm scripts, and environment variables. Basic Linux/Unix knowledge helps for systemd. Docker basics (images, containers) are assumed.

---

## Docker

### Concept (The "What")

**Docker** packages your application and its dependencies into an image. A container runs that image in isolation. **Multi-stage builds** compile TypeScript in one stage and copy only the runtime artifacts into a minimal final image. This keeps images small and secure.

### Context (The "Why")

"Works on my machine" disappears with Docker. The same image runs in dev, CI, and production. Multi-stage builds avoid shipping build tools (Node, npm, TypeScript) to production. Smaller images deploy faster and have fewer attack surfaces.

=== "The Code"

    ```dockerfile
    # Dockerfile
    FROM node:20-alpine AS builder

    WORKDIR /app

    COPY package*.json ./
    RUN npm ci

    COPY . .
    RUN npm run build

    # Production stage
    FROM node:20-alpine AS runner

    WORKDIR /app

    ENV NODE_ENV=production
    ENV PORT=3000

    COPY --from=builder /app/dist ./dist
    COPY --from=builder /app/package*.json ./
    RUN npm ci --omit=dev

    EXPOSE 3000

    HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
      CMD wget -qO- http://localhost:3000/health || exit 1

    CMD ["node", "dist/index.js"]
    ```

    ```plaintext
    # .dockerignore
    node_modules
    dist
    .git
    *.md
    .env
    .env.*
    ```

    ```bash
    # Build and run
    docker build -t my-api:latest .
    docker run -p 3000:3000 -e DATABASE_URL=postgres://... my-api:latest
    ```

=== "The Explanation"

    - **`AS builder`** — First stage; installs deps, runs build.
    - **`COPY --from=builder`** — Copies only `dist` and `package*.json` to final image.
    - **`npm ci --omit=dev`** — Production deps only; reproducible install.
    - **`HEALTHCHECK`** — Docker/Kubernetes use this to know if the app is healthy.
    - **`.dockerignore`** — Excludes files from build context; faster builds.

=== "The Terminal Output"

    ```bash
    docker build -t my-api:latest .
    # => [builder] ... build output ...
    # => [runner] ... ...
    # => exporting to image
    # => => writing image sha256:...

    docker run -p 3000:3000 -e DATABASE_URL=postgres://... my-api:latest
    # Listening on 3000
    ```

---

## PM2

### Concept (The "What")

**PM2** is a process manager for Node.js. It keeps your app running, restarts on crash, and supports clustering (multiple instances). **Zero-downtime reload** (`pm2 reload`) restarts workers one by one so the app stays available.

### Context (The "Why")

`node app.js` exits on uncaught errors. PM2 restarts automatically. Clustering uses all CPU cores. `pm2 reload` avoids downtime during deployments. PM2 also provides logging, monitoring, and startup script generation.

| Command | Purpose |
|---------|---------|
| `pm2 start` | Start app |
| `pm2 reload` | Zero-downtime restart |
| `pm2 scale` | Change cluster size |
| `pm2 logs` | View logs |
| `pm2 startup` | Generate systemd script |

=== "The Code"

    ```bash
    npm install -g pm2
    ```

    ```javascript
    // ecosystem.config.cjs
    module.exports = {
      apps: [
        {
          name: 'api',
          script: 'dist/index.js',
          instances: 2,
          exec_mode: 'cluster',
          env: { NODE_ENV: 'development' },
          env_production: { NODE_ENV: 'production' },
          max_memory_restart: '500M',
          error_file: './logs/err.log',
          out_file: './logs/out.log',
        },
      ],
    };
    ```

    ```bash
    # Start
    pm2 start ecosystem.config.cjs

    # Reload (zero-downtime)
    pm2 reload ecosystem.config.cjs --env production

    # Save process list for startup
    pm2 save
    pm2 startup
    ```

=== "The Explanation"

    - **`instances: 2`** — Run 2 workers; use `'max'` for all CPU cores.
    - **`exec_mode: 'cluster'`** — Cluster mode; load balanced across workers.
    - **`max_memory_restart`** — Restart if memory exceeds 500MB.
    - **`pm2 startup`** — Generates command to run PM2 on boot.

=== "The Terminal Output"

    ```bash
    pm2 start ecosystem.config.cjs --env production
    # [PM2] Starting ecosystem.config.cjs in cluster_mode
    # [PM2] Done.
    # ┌─────┬──────┬─────────────┬─────────┬─────────┬──────────┐
    # │ id  │ name │ mode        │ status │ cpu     │ memory   │
    # ├─────┼──────┼─────────────┼─────────┼─────────┼──────────┤
    # │ 0   │ api  │ cluster     │ online │ 0%      │ 45.2mb   │
    # │ 1   │ api  │ cluster     │ online │ 0%      │ 45.1mb   │
    # └─────┴──────┴─────────────┴─────────┴─────────┴──────────┘
    ```

---

## systemd

### Concept (The "What")

**systemd** is the init system on most Linux distributions. A **service unit** file defines how to run your Node.js app: the command, working directory, environment, and restart policy. systemd starts the app on boot and restarts it on failure.

### Context (The "Why")

For bare-metal or VPS deployments, systemd is the standard. It integrates with the OS: logging via journald, resource limits, and dependency management. No extra process manager needed.

=== "The Code"

    ```ini
    # /etc/systemd/system/my-api.service
    [Unit]
    Description=My TypeScript API
    After=network.target

    [Service]
    Type=simple
    User=app
    WorkingDirectory=/opt/my-api
    ExecStart=/usr/bin/node dist/index.js
    Restart=on-failure
    RestartSec=5
    Environment=NODE_ENV=production
    EnvironmentFile=/opt/my-api/.env
    StandardOutput=journal
    StandardError=journal

    [Install]
    WantedBy=multi-user.target
    ```

    ```bash
    # Enable and start
    sudo systemctl daemon-reload
    sudo systemctl enable my-api
    sudo systemctl start my-api
    sudo systemctl status my-api
    ```

=== "The Explanation"

    - **`After=network.target`** — Start after network is ready.
    - **`Restart=on-failure`** — Restart if process exits non-zero.
    - **`EnvironmentFile`** — Load env vars from file (secrets).
    - **`WantedBy=multi-user.target`** — Start when system reaches multi-user runlevel.

=== "The Terminal Output"

    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable my-api
    sudo systemctl start my-api
    sudo systemctl status my-api
    # ● my-api.service - My TypeScript API
    #    Loaded: loaded (/etc/systemd/system/my-api.service)
    #    Active: active (running)
    ```

---

## Vercel

### Concept (The "What")

**Vercel** is a serverless platform optimized for frontends and Node.js API routes. Deploy by connecting a Git repo; Vercel builds and deploys on push. Serverless functions scale to zero and scale up automatically.

### Context (The "Why")

Vercel excels at static sites and Next.js. For TypeScript APIs, you can use serverless functions. Zero config for many frameworks. Global CDN, automatic HTTPS, preview deployments per branch.

=== "The Code"

    ```bash
    npm i -g vercel
    vercel login
    vercel
    ```

    ```typescript
    // api/hello.ts (Vercel serverless function)
    import type { VercelRequest, VercelResponse } from '@vercel/node';

    export default function handler(req: VercelRequest, res: VercelResponse) {
      res.status(200).json({ message: 'Hello from Vercel!' });
    }
    ```

    ```json
    // vercel.json
    {
      "buildCommand": "npm run build",
      "outputDirectory": "dist",
      "functions": {
        "api/*.ts": {
          "runtime": "@vercel/node@3"
        }
      }
    }
    ```

=== "The Explanation"

    - **`api/hello.ts`** — Becomes `/api/hello` endpoint.
    - **`VercelRequest`, `VercelResponse`** — Typed request/response.
    - **`vercel`** — Deploys from current directory; links to project.

=== "The Terminal Output"

    ```bash
    vercel
    # Set up and deploy? [Y/n] y
    # Which scope? my-org
    # Link to existing project? [Y/n] n
    # What's your project's name? my-api
    # In which directory is your code located? ./
    # => Production: https://my-api.vercel.app
    ```

---

## Railway

### Concept (The "What")

**Railway** deploys from Git with minimal config. It detects Node.js projects, runs `npm run build` and `npm start`, and provisions databases. Good for full-stack apps and APIs that need persistent processes.

### Context (The "Why")

Railway is simple: connect repo, add env vars, deploy. No Dockerfile required for most Node apps. Built-in PostgreSQL, Redis. Pay per usage. Suits startups and side projects.

=== "The Code"

    ```json
    // package.json - Railway uses these
    {
      "scripts": {
        "build": "tsc && npm run bundle",
        "start": "node dist/index.js"
      }
    }
    ```

    ```json
    // railway.json (optional)
    {
      "build": {
        "builder": "NIXPACKS"
      },
      "deploy": {
        "startCommand": "node dist/index.js",
        "healthcheckPath": "/health",
        "restartPolicyType": "ON_FAILURE",
        "restartPolicyMaxRetries": 10
      }
    }
    ```

    ```bash
    # Deploy via CLI
    npm i -g @railway/cli
    railway login
    railway init
    railway up
    ```

=== "The Explanation"

    - **Nixpacks** — Railway's buildpack; detects Node, runs build.
    - **`healthcheckPath`** — Railway pings this to verify app is up.
    - **`railway up`** — Build and deploy from local directory.

=== "The Terminal Output"

    ```bash
    railway init
    # ? Select project: my-app
    railway up
    # Building...
    # Deploying...
    # => https://my-app.up.railway.app
    ```

---

## Fly.io

### Concept (The "What")

**Fly.io** runs containers on a global edge network. You provide a Dockerfile (or use a buildpack). Fly deploys to regions you choose. Good for APIs that benefit from low latency worldwide.

### Context (The "Why")

Fly.io gives you containers and VMs, not just serverless. You control the runtime. Multi-region deployment. Free tier for small apps. Suits APIs, WebSockets, and long-running processes.

=== "The Code"

    ```toml
    # fly.toml
    app = "my-typescript-api"

    [build]

    [env]
      NODE_ENV = "production"
      PORT = "8080"

    [http_service]
      internal_port = 8080
      force_https = true
      auto_stop_machines = true
      auto_start_machines = true
      min_machines_running = 1
      processes = ["app"]

    [[vm]]
      memory = "256mb"
      cpu_kind = "shared"
      cpus = 1
    ```

    ```bash
    # Deploy
    flyctl launch
    flyctl deploy
    flyctl status
    ```

=== "The Explanation"

    - **`internal_port`** — App listens here; Fly proxies external traffic.
    - **`auto_stop_machines`** — Scale to zero when idle (saves cost).
    - **`min_machines_running`** — Keep at least 1 for availability.
    - **`flyctl deploy`** — Builds from Dockerfile, deploys to Fly.

=== "The Terminal Output"

    ```bash
    flyctl launch
    # Creating app in /path/to/project
    # ? App Name: my-typescript-api
    # ? Region: ord (Chicago)

    flyctl deploy
    # ==> Building image
    # ==> Pushing image done
    # ==> Deploying my-typescript-api
    # ==> v0 deployed successfully
    ```

---

## Complete Runnable Example: Docker + PM2

!!! abstract "Complete Deployment Example"
    This example combines a minimal Express API with a multi-stage Dockerfile. Run `npm run build` first, then `docker build` and `docker run`.

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response } from 'express';

    const app = express();
    const port = process.env['PORT'] ?? 3000;

    app.get('/health', (_req: Request, res: Response) => {
      res.json({ status: 'ok', pid: process.pid });
    });

    app.get('/', (_req: Request, res: Response) => {
      res.json({ message: 'Deployed!' });
    });

    app.listen(port, () => {
      console.log(`Listening on ${port}`);
    });
    ```

    ```dockerfile
    # Dockerfile
    FROM node:20-alpine AS builder
    WORKDIR /app
    COPY package*.json ./
    RUN npm ci
    COPY . .
    RUN npm run build

    FROM node:20-alpine
    WORKDIR /app
    ENV NODE_ENV=production
    COPY --from=builder /app/dist ./dist
    COPY --from=builder /app/package*.json ./
    RUN npm ci --omit=dev
    EXPOSE 3000
    CMD ["node", "dist/index.js"]
    ```

    ```bash
    # Build and run
    docker build -t my-api .
    docker run -p 3000:3000 my-api
    ```

=== "The Explanation"

    - **`/health`** — Liveness endpoint; Kubernetes/Docker use for health checks.
    - **`process.pid`** — Confirms which process instance responded (useful with clustering).
    - **Multi-stage Dockerfile** — Builder stage compiles TypeScript; runner stage only has production artifacts.
    - **`npm ci --omit=dev`** — Reproducible install; no dev dependencies in production image.

=== "The Terminal Output"

    ```bash
    docker build -t my-api .
    # => [builder] ... build output ...
    # => [runner] ... ...
    # => exporting to image

    docker run -p 3000:3000 my-api
    # Listening on 3000

    curl http://localhost:3000/health
    # {"status":"ok","pid":1}

    curl http://localhost:3000/
    # {"message":"Deployed!"}
    ```

---

## Summary

| Platform | Best For | Key Feature |
|----------|----------|-------------|
| **Docker** | Any environment | Consistent, portable images |
| **PM2** | Node.js on VPS | Clustering, zero-downtime reload |
| **systemd** | Linux servers | OS integration, boot persistence |
| **Vercel** | Frontends, serverless APIs | Git deploy, CDN, zero config |
| **Railway** | Full-stack, APIs | Simple deploy, add-ons |
| **Fly.io** | Global APIs | Edge containers, multi-region |

!!! tip "Health Endpoint"
    Always expose a `/health` or `/ready` endpoint. Docker, Kubernetes, and cloud platforms use it for liveness probes.

!!! abstract "Secrets"
    Never commit secrets. Use environment variables, `EnvironmentFile` in systemd, or platform secret managers (Vercel, Railway, Fly).
