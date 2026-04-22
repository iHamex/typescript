# Node.js Fundamentals

Node.js is a JavaScript runtime built on Chrome's V8 engine. It enables you to run TypeScript and JavaScript on the server, outside the browser. Understanding Node.js fundamentals—the event loop, modules, buffers, and the process object—is essential for building robust backend applications.

## Overview

Node.js uses a **single-threaded event loop** to handle concurrent operations. Instead of blocking on I/O, it delegates work to the system kernel and continues executing. When I/O completes, callbacks run. This model makes Node.js efficient for I/O-bound workloads like APIs, file handling, and network services.

## What You Will Learn

- How the **event loop** schedules and executes work
- **CommonJS** and **ES modules** in Node.js
- **Buffers** for binary data handling
- The **process** object for environment, signals, and lifecycle
- Practical patterns for async operations

## Prerequisites

You should understand TypeScript basics (types, functions, async/await). Familiarity with JavaScript promises and callbacks is helpful.

---

## The Event Loop

### Concept (The "What")

The **event loop** is Node.js's mechanism for handling asynchronous operations. It continuously checks a queue of tasks and executes them when the call stack is empty. Tasks come from timers, I/O callbacks, and microtasks (promises).

### Context (The "Why")

Without the event loop, a single thread would block on every file read or network request. The event loop lets Node.js handle thousands of concurrent connections by deferring I/O and running callbacks when data is ready.

=== "The Code"

    ```typescript
    // event-loop-demo.ts
    import { readFile } from 'node:fs/promises';

    async function demonstrateEventLoop(): Promise<void> {
      console.log('1. Sync: Start');

      setTimeout(() => console.log('4. Macro: setTimeout'), 0);

      Promise.resolve().then(() => console.log('3. Micro: Promise'));

      const data = await readFile('package.json', 'utf-8');
      console.log('5. Async I/O: File read complete, length:', data.length);

      console.log('2. Sync: End');
    }

    demonstrateEventLoop();
    ```

=== "The Explanation"

    - **Execution order**: Sync code runs first (`1`, `2`), then microtasks (`3`), then macro tasks (`4`), then I/O callbacks (`5`).
    - **`setTimeout(..., 0)`** — Schedules a macro task. It does not run immediately; it waits for the current tick and microtasks.
    - **`Promise.resolve().then()`** — Schedules a microtask. Microtasks run before the next macro task.
    - **`await readFile()`** — Yields to the event loop; when the file is read, execution resumes.

=== "The Terminal Output"

    ```bash
    npx tsx event-loop-demo.ts
    # 1. Sync: Start
    # 2. Sync: End
    # 3. Micro: Promise
    # 4. Macro: setTimeout
    # 5. Async I/O: File read complete, length: 123
    ```

---

## Event Loop Phases

| Phase | Purpose |
|-------|---------|
| **Timers** | `setTimeout`, `setInterval` callbacks |
| **Pending callbacks** | Deferred I/O callbacks |
| **Idle, prepare** | Internal use |
| **Poll** | Retrieve new I/O events; execute I/O callbacks |
| **Check** | `setImmediate` callbacks |
| **Close** | `socket.on('close')` and similar |

=== "The Code"

    ```typescript
    // event-loop-phases.ts
    async function phases(): Promise<void> {
      setTimeout(() => console.log('Phase: Timers'), 0);
      setImmediate(() => console.log('Phase: Check'));

      await new Promise((r) => process.nextTick(r));
      console.log('nextTick runs before any phase');
    }

    phases();
    ```

=== "The Explanation"

    - **`setImmediate`** — Runs in the Check phase, after I/O callbacks.
    - **`process.nextTick`** — Runs before the next phase. Use sparingly; it can starve the event loop.

=== "The Terminal Output"

    ```bash
    npx tsx event-loop-phases.ts
    # nextTick runs before any phase
    # Phase: Timers
    # Phase: Check
    ```

---

## CommonJS and ES Modules

### Concept (The "What")

Node.js supports two module systems: **CommonJS** (CJS) with `require`/`module.exports`) and **ES modules** (ESM) with `import`/`export`. TypeScript compiles to either format based on `tsconfig.json`.

### Context (The "Why")

Legacy Node.js used CommonJS. Modern projects prefer ESM for static analysis, tree-shaking, and top-level await. Knowing both helps you work with existing packages and migrate gradually.

| Feature | CommonJS | ES Modules |
|---------|----------|------------|
| Syntax | `require()`, `module.exports` | `import`, `export` |
| Loading | Synchronous | Asynchronous |
| Top-level await | No | Yes |
| Default | `.cjs` or `"type": "commonjs"` | `"type": "module"` or `.mts` |

=== "The Code"

    ```typescript
    // math.ts (ESM)
    export function add(a: number, b: number): number {
      return a + b;
    }

    export function multiply(a: number, b: number): number {
      return a * b;
    }
    ```

    ```typescript
    // main.ts
    import { add, multiply } from './math.js';

    console.log(add(2, 3));
    console.log(multiply(4, 5));
    ```

=== "The Explanation"

    - **`.js` in import** — When using ESM with TypeScript, use `.js` extensions in imports (TypeScript resolves to `.ts` at compile time).
    - **Named exports** — Use `export` for individual functions; `import { add }` for selective imports.

=== "The Terminal Output"

    ```bash
    npx tsx main.ts
    # 5
    # 20
    ```

---

## Buffers

### Concept (The "What")

A **Buffer** is a fixed-size chunk of memory for raw binary data. It is a subclass of `Uint8Array` and is used when reading files, handling network packets, or working with binary protocols.

### Context (The "Why")

Strings and numbers are not enough for binary data. Buffers provide a typed array view over raw bytes, essential for file I/O, crypto, and protocols like WebSockets.

=== "The Code"

    ```typescript
    // buffer-demo.ts
    import { Buffer } from 'node:buffer';

    const buf = Buffer.alloc(8);
    buf.writeUInt32BE(42, 0);
    buf.writeUInt32BE(100, 4);

    console.log(buf);
    console.log(buf.readUInt32BE(0));
    console.log(buf.readUInt32BE(4));

    const fromString = Buffer.from('Hello', 'utf-8');
    console.log(fromString.toString('base64'));
    ```

=== "The Explanation"

    - **`Buffer.alloc(8)`** — Creates an 8-byte buffer, zero-filled.
    - **`writeUInt32BE`** / **`readUInt32BE`** — Big-endian 32-bit unsigned integers.
    - **`Buffer.from('Hello', 'utf-8')`** — Encodes a string to bytes.
    - **`toString('base64')`** — Decodes bytes to a Base64 string.

=== "The Terminal Output"

    ```bash
    npx tsx buffer-demo.ts
    # <Buffer 00 00 00 2a 00 00 00 64>
    # 42
    # 100
    # SGVsbG8=
    ```

---

## The Process Object

### Concept (The "What")

The **`process`** object is a global that provides information about and control over the current Node.js process. It exposes environment variables, command-line arguments, exit codes, and signal handlers.

### Context (The "Why")

Backend apps need to read configuration from the environment, handle graceful shutdown, and respond to signals like `SIGTERM`. The `process` object is the gateway to all of this.

=== "The Code"

    ```typescript
    // process-demo.ts
    console.log('PID:', process.pid);
    console.log('Node version:', process.version);
    console.log('Platform:', process.platform);
    console.log('Args:', process.argv.slice(2));

    const port = process.env['PORT'] ?? '3000';
    console.log('Port from env:', port);

    process.on('SIGTERM', () => {
      console.log('SIGTERM received, shutting down...');
      process.exit(0);
    });
    ```

=== "The Explanation"

    - **`process.pid`** — Process ID.
    - **`process.argv`** — Command-line arguments; `slice(2)` skips `node` and script path.
    - **`process.env`** — Environment variables; use `process.env['PORT']` for strict typing.
    - **`process.on('SIGTERM', ...)`** — Handles graceful shutdown when a process manager sends SIGTERM.

---

## Complete Runnable Example

=== "The Code"

    ```typescript
    // server-bootstrap.ts
    import { createServer } from 'node:http';

    const port = Number(process.env['PORT']) || 3000;

    const server = createServer((req, res) => {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(
        JSON.stringify({
          message: 'Hello from Node.js',
          pid: process.pid,
          uptime: process.uptime(),
        })
      );
    });

    server.listen(port, () => {
      console.log(`Server running at http://localhost:${port}`);
    });

    process.on('SIGTERM', () => {
      server.close(() => {
        console.log('Server closed');
        process.exit(0);
      });
    });
    ```

=== "The Explanation"

    - **`createServer`** — Native HTTP server; callback receives `req` and `res`.
    - **`res.writeHead`** — Sets status and headers; `res.end` sends body.
    - **`server.close`** — Stops accepting new connections; callback runs when existing connections close.
    - **`process.on('SIGTERM')`** — Graceful shutdown on container or process manager signal.

=== "The Terminal Output"

    ```bash
    npx tsx server-bootstrap.ts
    # Server running at http://localhost:3000
    # (curl http://localhost:3000 returns JSON)
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| Event loop | Sync → microtasks → macro tasks → I/O |
| Modules | Prefer ESM; use `.js` in imports when targeting ESM |
| Buffers | Use for binary data; `alloc`, `from`, `read*`, `write*` |
| Process | `env`, `argv`, `pid`, `on('SIGTERM')` for config and shutdown |

!!! tip "Best Practices"
    - Avoid blocking the event loop with CPU-heavy sync code.
    - Use `process.env` for configuration; validate at startup.
    - Handle `SIGTERM` and `SIGINT` for graceful shutdown.
    - Prefer `node:fs/promises` over callback-based `fs` for async file I/O.
