# Logging

Logging records application events for debugging and monitoring. This chapter covers `console` APIs, Winston and Pino for structured logging, log levels, and formatting for production.

## Overview

`console.log` is fine for quick debugging but lacks levels, structure, and transport control. Production logging needs levels (debug, info, warn, error), structured output (JSON for log aggregators), and configurable transports (file, stdout, remote).

## What You Will Learn

- **Console** — `log`, `error`, `warn`, `debug`, and formatting
- **Winston** — Configurable logger with transports and levels
- **Pino** — Fast JSON logger for Node.js
- **Structured logging** — JSON output and context objects

## Prerequisites

You should understand async/await and basic Node.js. Examples assume Node.js 20+ and ESM.

---

## Console APIs

### Concept (The "What")

The `console` object provides `log`, `info`, `warn`, `error`, and `debug`. It supports format strings (`%s`, `%d`, `%o`) and multiple arguments. Output goes to stdout (log, info, debug) or stderr (warn, error).

### Context (The "Why")

For scripts and quick debugging, `console` is sufficient. `console.error` for errors ensures they go to stderr. Format strings avoid string concatenation.

=== "The Code"

    ```typescript
    // logging-console.ts
    const user = { id: 1, name: "Alice" };
    const count = 42;

    console.log("User:", user);
    console.log("Count: %d, User: %o", count, user);
    console.info("Info message");
    console.warn("Warning message");
    console.error("Error message");
    console.debug("Debug message");

    console.table([
      { id: 1, name: "Alice" },
      { id: 2, name: "Bob" },
    ]);

    console.time("operation");
    await new Promise((r) => setTimeout(r, 50));
    console.timeEnd("operation");
    ```

=== "The Explanation"

    - **`%d`** — Number; `%s` — string; `%o` — object (pretty-print).
    - **`console.table`** — Renders arrays of objects as tables.
    - **`console.time` / `timeEnd`** — Measure elapsed time between calls.
    - **stderr** — `warn` and `error` go to stderr; useful for redirecting errors.

=== "The Terminal Output"

    ```bash
    User: { id: 1, name: 'Alice' }
    Count: 42, User: { id: 1, name: 'Alice' }
    Info message
    Warning message
    Error message
    Debug message
    ┌─────┬────┬───────┐
    │ idx │ id │ name  │
    ├─────┼────┼───────┤
    │  0  │ 1  │ Alice │
    │  1  │ 2  │ Bob   │
    └─────┴────┴───────┘
    operation: 50.123ms
    ```

---

## Winston

### Concept (The "What")

**Winston** is a logging library with multiple transports (console, file, HTTP), log levels, and formatters. Create a logger, configure transports, and call `logger.info()`, `logger.error()`, etc.

### Context (The "Why")

Production apps need different outputs per environment: pretty console in dev, JSON files in prod. Winston supports multiple transports and custom formats.

=== "The Code"

    ```typescript
    // logging-winston.ts
    import winston from "winston";

    const logger = winston.createLogger({
      level: process.env.LOG_LEVEL ?? "info",
      format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.json()
      ),
      transports: [
        new winston.transports.Console({
          format: winston.format.combine(
            winston.format.colorize(),
            winston.format.simple()
          ),
        }),
      ],
    });

    logger.info("Application started");
    logger.info("User action", { userId: 1, action: "login" });
    logger.warn("Rate limit approaching", { current: 95, limit: 100 });
    logger.error("Database connection failed", { error: "ECONNREFUSED" });
    ```

=== "The Explanation"

    - **`level`** — Only logs at or above this level. `debug` < `info` < `warn` < `error`.
    - **`winston.format.json()`** — Output as JSON for log aggregators.
    - **`winston.format.simple()`** — Human-readable for console.
    - **Second argument** — Context object; merged into log output.

=== "The Terminal Output"

    ```bash
    {"level":"info","message":"Application started","timestamp":"..."}
    {"level":"info","message":"User action","userId":1,"action":"login","timestamp":"..."}
    {"level":"warn","message":"Rate limit approaching","current":95,"limit":100,"timestamp":"..."}
    {"level":"error","message":"Database connection failed","error":"ECONNREFUSED","timestamp":"..."}
    ```

---

## Pino

### Concept (The "What")

**Pino** is a fast JSON logger. It uses minimal CPU and outputs structured JSON by default. Child loggers add context; use `pino-pretty` for human-readable dev output.

### Context (The "Why")

High-throughput apps need fast logging. Pino is significantly faster than Winston. JSON output works with ELK, Datadog, and other aggregators.

=== "The Code"

    ```typescript
    // logging-pino.ts
    import pino from "pino";

    const logger = pino({
      level: process.env.LOG_LEVEL ?? "info",
    });

    const reqLogger = logger.child({ requestId: "req-123" });

    logger.info("Server started");
    reqLogger.info({ userId: 1 }, "User logged in");
    reqLogger.error({ err: new Error("DB error") }, "Request failed");
    ```

=== "The Explanation"

    - **`logger.child({ ... })`** — Child logger with persistent context. All logs include `requestId`.
    - **First arg to `info`** — Bind object (merged into log). Second arg — message.
    - **`{ err }`** — Pino serializes Error objects with stack traces.
    - **JSON by default** — No formatter needed for production.

=== "The Terminal Output"

    ```bash
    {"level":30,"time":...,"msg":"Server started"}
    {"level":30,"time":...,"requestId":"req-123","userId":1,"msg":"User logged in"}
    {"level":50,"time":...,"requestId":"req-123","err":{"type":"Error","message":"DB error",...},"msg":"Request failed"}
    ```

---

## Structured Logging Best Practices

### Concept (The "What")

**Structured logging** means logs are key-value pairs (or JSON) instead of free-form strings. Include `timestamp`, `level`, `message`, and context (requestId, userId, etc.). Avoid logging sensitive data.

### Context (The "Why")

Log aggregators query by fields. A string like "User 123 logged in" is hard to filter; `{ userId: 123, action: "login" }` is queryable. Structured logs enable alerting and dashboards.

=== "The Code"

    ```typescript
    // logging-structured.ts
    import pino from "pino";

    const logger = pino();

    function logRequest(
      requestId: string,
      method: string,
      path: string,
      statusCode: number,
      durationMs: number
    ): void {
      logger.info({
        requestId,
        method,
        path,
        statusCode,
        durationMs,
        msg: "Request completed",
      });
    }

    logRequest("req-1", "GET", "/users", 200, 45);
    logRequest("req-2", "POST", "/login", 401, 12);
    ```

=== "The Explanation"

    - **Consistent shape** — Same fields every time; easy to query.
    - **`msg`** — Pino uses `msg` for the human-readable message.
    - **No PII in logs** — Avoid passwords, tokens, full emails.
    - **`durationMs`** — Numeric; enables percentile and avg queries.

=== "The Terminal Output"

    ```bash
    {"level":30,"time":...,"requestId":"req-1","method":"GET","path":"/users","statusCode":200,"durationMs":45,"msg":"Request completed"}
    {"level":30,"time":...,"requestId":"req-2","method":"POST","path":"/login","statusCode":401,"durationMs":12,"msg":"Request completed"}
    ```

---

## Summary

| Tool | Use Case |
|------|----------|
| console | Scripts, quick debug |
| Winston | Multiple transports, custom formats |
| Pino | High performance, JSON default |
| Structured logs | Queryable, aggregator-friendly |

!!! note "Log Levels"
    Use `debug` for verbose dev logs; `info` for normal operations; `warn` for recoverable issues; `error` for failures. Set level via `LOG_LEVEL` env var.

!!! abstract "Child Loggers"
    Create a child logger per request with `requestId`. All logs in that request include the ID for tracing.
