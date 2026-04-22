# Monitoring

Production applications need visibility into errors, performance, and business metrics. This chapter covers application monitoring, error tracking with Sentry, custom metrics, and health checks with complete runnable examples.

## Overview

**Monitoring** answers: Is the app healthy? Where do errors occur? How fast are requests? **Error tracking** captures exceptions with context (stack traces, user, environment). **Metrics** quantify throughput, latency, and custom business events. Together they enable proactive incident response and data-driven optimization.

## What You Will Learn

- **Application monitoring** — Health checks, structured logging, and observability basics
- **Sentry** — Error tracking, release tracking, and performance monitoring
- **Custom metrics** — Counters, histograms, and dashboards
- **Logging best practices** — Correlation IDs, log levels, and aggregation

## Prerequisites

You should understand Express or similar Node.js frameworks, async/await, and environment variables. Familiarity with HTTP status codes and REST APIs helps.

---

!!! abstract "Observability Stack"
    Combine health checks (liveness/readiness), error tracking (Sentry), metrics (Prometheus), and structured logging for full visibility.

## Health Checks

### Concept (The "What")

**Health checks** are endpoints that report application status. **Liveness** indicates the process is running. **Readiness** indicates the app can accept traffic (e.g., database connected). Load balancers and orchestrators use these to route traffic and restart unhealthy instances.

### Context (The "Why")

Without health checks, a crashed app may still receive traffic. A DB disconnect may go unnoticed until users report errors. Health endpoints let infrastructure detect and recover from failures automatically.

| Endpoint | Purpose |
|----------|---------|
| `/health` or `/live` | Process alive |
| `/ready` or `/health/ready` | Ready for traffic (DB, cache OK) |

=== "The Code"

    ```typescript
    // src/health.ts
    import { Request, Response } from 'express';

    let dbConnected = false;

    export function setDbConnected(connected: boolean): void {
      dbConnected = connected;
    }

    export function liveness(_req: Request, res: Response): void {
      res.status(200).json({ status: 'ok', timestamp: new Date().toISOString() });
    }

    export function readiness(_req: Request, res: Response): void {
      if (!dbConnected) {
        res.status(503).json({
          status: 'degraded',
          reason: 'database not connected',
        });
        return;
      }
      res.status(200).json({ status: 'ready' });
    }
    ```

    ```typescript
    // src/index.ts
    import express from 'express';
    import { liveness, readiness } from './health.js';

    const app = express();

    app.get('/health', liveness);
    app.get('/health/ready', readiness);

    app.listen(3000);
    ```

=== "The Explanation"

    - **`liveness`** — Always 200 if process runs; no external dependencies.
    - **`readiness`** — 503 if DB down; load balancer stops sending traffic.
    - **`setDbConnected`** — Call when DB connection is established/lost.
    - **Kubernetes** uses `livenessProbe` and `readinessProbe` with these URLs.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/health
    # {"status":"ok","timestamp":"2026-02-25T12:00:00.000Z"}

    curl http://localhost:3000/health/ready
    # {"status":"ready"}  (when DB connected)
    # {"status":"degraded","reason":"database not connected"}  (when DB down)
    ```

---

## Sentry Error Tracking

### Concept (The "What")

**Sentry** captures unhandled exceptions and manual error reports. It records stack traces, user context, breadcrumbs (user actions before the error), and release info. You get alerts, grouping, and trend analysis in the Sentry dashboard.

### Context (The "Why")

`console.error` and log files don't aggregate across instances. Sentry centralizes errors, deduplicates them, and notifies you. You see exactly which line failed, for which user, in which release.

=== "The Code"

    ```bash
    npm install @sentry/node
    ```

    ```typescript
    // src/index.ts - Must init Sentry before any other imports
    import * as Sentry from '@sentry/node';

    Sentry.init({
      dsn: process.env['SENTRY_DSN'],
      environment: process.env['NODE_ENV'] ?? 'development',
      tracesSampleRate: 0.2,
    });

    import express, { Request, Response, NextFunction } from 'express';

    const app = express();

    app.use(Sentry.Handlers.requestHandler());
    app.use(Sentry.Handlers.tracingHandler());

    app.get('/error', () => {
      throw new Error('Intentional error for Sentry');
    });

    app.use(Sentry.Handlers.errorHandler());

    app.use((err: Error, _req: Request, res: Response, _next: NextFunction) => {
      Sentry.captureException(err);
      res.status(500).json({ error: 'Internal Server Error' });
    });

    app.listen(3000);
    ```

=== "The Explanation"

    - **`requestHandler`** — Adds request data to Sentry scope.
    - **`tracingHandler`** — Enables performance tracing.
    - **`errorHandler`** — Captures errors and sends to Sentry.
    - **Init first** — Sentry must be initialized before other imports to capture all errors.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/error
    # {"error":"Internal Server Error"}
    # (Error appears in Sentry dashboard with stack trace, request context)
    ```

---

## Sentry Performance Monitoring

### Concept (The "What")

**Sentry Performance** records transaction durations (e.g., HTTP requests) and spans (e.g., DB queries). You see slow endpoints, N+1 queries, and bottlenecks. Sampling controls cost while preserving visibility.

### Context (The "Why")

Errors tell you *what* broke; performance tells you *where* it's slow. Users abandon slow pages. Sentry correlates slow transactions with errors, so you see if timeouts cause failures.

=== "The Code"

    ```typescript
    // src/index.ts
    import * as Sentry from '@sentry/node';

    Sentry.init({
      dsn: process.env['SENTRY_DSN'],
      tracesSampleRate: 0.2,
      profilesSampleRate: 0.1,
    });

    import express from 'express';

    const app = express();

    app.use(Sentry.Handlers.requestHandler());
    app.use(Sentry.Handlers.tracingHandler());

    app.get('/slow', async (_req, res) => {
      const span = Sentry.startInactiveSpan({
        op: 'task',
        name: 'slow-operation',
      });
      await new Promise((r) => setTimeout(r, 2000));
      span?.end();
      res.json({ done: true });
    });

    app.use(Sentry.Handlers.errorHandler());

    app.listen(3000);
    ```

=== "The Explanation"

    - **`tracesSampleRate: 0.2`** — Sample 20% of transactions.
    - **`startInactiveSpan`** — Custom span for specific operations.
    - **`profilesSampleRate`** — CPU profiling for sampled transactions.
    - **`tracingHandler`** — Automatically creates HTTP transaction spans.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/slow
    # (takes 2 seconds)
    # {"done":true}
    # (Transaction appears in Sentry Performance with slow-operation span)
    ```

---

## Custom Metrics

### Concept (The "What")

**Custom metrics** track business and operational data: request counts, latency percentiles, cache hit rates, orders per minute. Use a metrics library (e.g., `prom-client` for Prometheus) or a hosted service (Datadog, New Relic).

### Context (The "Why")

Health checks and errors aren't enough. You need to know: How many requests per second? What's p99 latency? How many signups today? Metrics drive capacity planning and alerting.

=== "The Code"

    ```bash
    npm install prom-client
    ```

    ```typescript
    // src/metrics.ts
    import { Registry, Counter, Histogram } from 'prom-client';

    export const register = new Registry();

    export const httpRequestsTotal = new Counter({
      name: 'http_requests_total',
      help: 'Total HTTP requests',
      labelNames: ['method', 'path', 'status'],
      registers: [register],
    });

    export const httpRequestDuration = new Histogram({
      name: 'http_request_duration_seconds',
      help: 'HTTP request duration',
      labelNames: ['method', 'path'],
      buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5],
      registers: [register],
    });
    ```

    ```typescript
    // src/index.ts
    import express, { Request, Response, NextFunction } from 'express';
    import { register, httpRequestsTotal, httpRequestDuration } from './metrics.js';

    const app = express();

    app.use((req: Request, res: Response, next: NextFunction) => {
      const start = Date.now();
      res.on('finish', () => {
        const duration = (Date.now() - start) / 1000;
        httpRequestDuration.observe({ method: req.method, path: req.path }, duration);
        httpRequestsTotal.inc({ method: req.method, path: req.path, status: res.statusCode.toString() });
      });
      next();
    });

    app.get('/metrics', async (_req, res) => {
      res.set('Content-Type', register.contentType);
      res.send(await register.metrics());
    });

    app.get('/', (_req, res) => res.json({ ok: true }));

    app.listen(3000);
    ```

=== "The Explanation"

    - **`Counter`** — Monotonically increasing (requests, errors).
    - **`Histogram`** — Distribution of values (latency); produces percentiles.
    - **`res.on('finish')`** — Record metrics after response is sent.
    - **`/metrics`** — Prometheus scrapes this endpoint.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/metrics
    # # HELP http_requests_total Total HTTP requests
    # # TYPE http_requests_total counter
    # http_requests_total{method="GET",path="/",status="200"} 42
    # ...
    ```

---

## Structured Logging

### Concept (The "What")

**Structured logging** outputs JSON instead of plain text. Each log entry has fields: `timestamp`, `level`, `message`, `requestId`, `userId`. Log aggregators (Datadog, ELK, CloudWatch) index these for search and alerting.

### Context (The "Why")

`console.log('User 123 did X')` is hard to query. Structured logs enable: "Show all errors for requestId abc" or "Count 5xx by endpoint." Correlation IDs tie logs across services.

=== "The Code"

    ```typescript
    // src/logger.ts
    const LOG_LEVELS = ['debug', 'info', 'warn', 'error'] as const;
    type LogLevel = (typeof LOG_LEVELS)[number];

    interface LogEntry {
      timestamp: string;
      level: LogLevel;
      message: string;
      requestId?: string;
      [key: string]: unknown;
    }

    export function createLogger(requestId?: string) {
      return {
        info(message: string, meta?: Record<string, unknown>) {
          log('info', message, meta);
        },
        error(message: string, meta?: Record<string, unknown>) {
          log('error', message, meta);
        },
      };

      function log(level: LogLevel, message: string, meta?: Record<string, unknown>) {
        const entry: LogEntry = {
          timestamp: new Date().toISOString(),
          level,
          message,
          ...(requestId && { requestId }),
          ...meta,
        };
        console.log(JSON.stringify(entry));
      }
    }
    ```

=== "The Explanation"

    - **`JSON.stringify`** — One log per line; easy to parse.
    - **`requestId`** — Propagate across services for tracing.
    - **`createLogger(requestId)`** — Logger with request context.

!!! ts57 "satisfies for Log Entry"
    Use `satisfies` to ensure log entries conform to expected shape without losing literal types for `level`.

=== "The Terminal Output"

    ```bash
    # JSON log output (one per line)
    {"timestamp":"2026-02-25T12:00:00.000Z","level":"info","message":"Request completed","requestId":"abc-123"}
    {"timestamp":"2026-02-25T12:00:01.000Z","level":"error","message":"Database error","requestId":"abc-123","code":"ECONNREFUSED"}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| **Health checks** | `/health` (liveness), `/ready` (readiness) |
| **Sentry** | Init first, use `requestHandler`/`errorHandler`/`tracingHandler` |
| **Metrics** | Prometheus `Counter`/`Histogram`, expose `/metrics` |
| **Logging** | JSON, requestId, structured fields |

!!! tip "Sentry DSN"
    Create a project at sentry.io to get a DSN. Use different projects or environments for dev/staging/prod.

!!! abstract "Sampling"
    Use `tracesSampleRate` and `profilesSampleRate` to control Sentry cost. 0.1–0.2 is often sufficient for production.
