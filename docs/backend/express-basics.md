# Express Basics

Express is the most popular web framework for Node.js. It provides a minimal, unopinionated layer for routing, middleware, and HTTP handling. This chapter covers setup, routing, middleware, and error handling with TypeScript.

## Overview

Express lets you define routes, attach middleware (functions that run before or after handlers), and return responses. It does not impose a project structure or ORM—you choose those. This flexibility makes Express ideal for APIs, microservices, and full-stack apps.

## What You Will Learn

- Express setup with TypeScript
- **Routing** — GET, POST, route parameters, and route groups
- **Middleware** — request/response flow, `next()`, and ordering
- **Error handling** — centralized error middleware
- A complete runnable API example

## Prerequisites

You should understand Node.js fundamentals (event loop, modules) and basic HTTP (methods, status codes). Familiarity with async/await is required.

---

## Express Setup

### Concept (The "What")

An Express app is created with `express()` and configured with methods like `use()`, `get()`, and `listen()`. TypeScript types come from `@types/express`.

### Context (The "Why")

A minimal setup gets you running quickly. Adding TypeScript ensures type-safe request/response handling and catches errors at compile time.

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response } from 'express';

    const app = express();
    const port = process.env['PORT'] ?? 3000;

    app.get('/', (_req: Request, res: Response) => {
      res.send('Hello Express!');
    });

    app.listen(port, () => {
      console.log(`Server at http://localhost:${port}`);
    });
    ```

=== "The Explanation"

    - **`express()`** — Creates the app instance.
    - **`app.get(path, handler)`** — Registers a GET route.
    - **`Request`**, **`Response`** — Typed from `@types/express`.
    - **`res.send()`** — Sends a response; sets `Content-Type` automatically for strings and objects.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # Server at http://localhost:3000

    curl http://localhost:3000/
    # Hello Express!
    ```

---

## Routing

### Concept (The "What")

**Routing** maps HTTP methods and URL patterns to handler functions. Express supports path parameters, query strings, and route grouping via `Router`.

### Context (The "Why")

RESTful APIs need clear URL structures. Route parameters (`/users/:id`) and query strings (`?page=1`) are standard patterns. `Router` keeps large apps organized.

| Method | Purpose |
|--------|---------|
| `get` | Read resource |
| `post` | Create resource |
| `put` | Replace resource |
| `patch` | Partial update |
| `delete` | Remove resource |

=== "The Code"

    ```typescript
    // src/routes/users.ts
    import { Router, Request, Response } from 'express';

    const router = Router();

    router.get('/', (_req: Request, res: Response) => {
      res.json({ users: [] });
    });

    router.get('/:id', (req: Request, res: Response) => {
      const id = req.params['id'];
      res.json({ id, name: 'User ' + id });
    });

    router.post('/', (req: Request, res: Response) => {
      const body = req.body as { name: string };
      res.status(201).json({ id: 1, name: body.name });
    });

    export default router;
    ```

    ```typescript
    // src/index.ts
    import express from 'express';
    import usersRouter from './routes/users.js';

    const app = express();
    app.use(express.json());
    app.use('/users', usersRouter);

    app.listen(3000);
    ```

=== "The Explanation"

    - **`req.params['id']`** — Route parameter from `/users/:id`.
    - **`req.body`** — Parsed JSON body; requires `express.json()` middleware.
    - **`app.use('/users', usersRouter)`** — Mounts router at `/users`; routes become `/users`, `/users/:id`, etc.

---

## Middleware

### Concept (The "What")

**Middleware** is a function with signature `(req, res, next) => void`. It runs in order. Calling `next()` passes control to the next middleware or route handler. Not calling `next()` (or sending a response) stops the chain.

### Context (The "Why")

Middleware handles cross-cutting concerns: logging, authentication, body parsing, CORS. You compose behavior without duplicating code in every route.

| Position | Purpose |
|----------|---------|
| Before routes | Parsing, logging, auth |
| After routes | 404 handler |
| With 4 args | Error middleware |

=== "The Code"

    ```typescript
    // src/middleware/logger.ts
    import { Request, Response, NextFunction } from 'express';

    export function logger(req: Request, _res: Response, next: NextFunction): void {
      console.log(`${req.method} ${req.path}`);
      next();
    }
    ```

    ```typescript
    // src/index.ts
    import express from 'express';
    import { logger } from './middleware/logger.js';

    const app = express();
    app.use(express.json());
    app.use(logger);

    app.get('/health', (_req, res) => res.json({ status: 'ok' }));

    app.use((_req, res) => {
      res.status(404).json({ error: 'Not Found' });
    });

    app.listen(3000);
    ```

=== "The Explanation"

    - **`next()`** — Must be called to continue the chain; omit to "short-circuit."
    - **`NextFunction`** — Type for the `next` parameter.
    - **404 handler** — Placed after all routes; catches unmatched requests.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # GET /health
    curl http://localhost:3000/health
    # {"status":"ok"}

    curl http://localhost:3000/nonexistent
    # {"error":"Not Found"}
    ```

---

## Error Handling

### Concept (The "What")

**Error middleware** has four parameters: `(err, req, res, next)`. Express recognizes it by the signature and routes errors to it. You can throw or pass errors to `next(err)` from route handlers.

### Context (The "Why")

Centralized error handling avoids repeating try/catch in every route. You can log errors, format responses, and return consistent error shapes.

=== "The Code"

    ```typescript
    // src/middleware/errorHandler.ts
    import { Request, Response, NextFunction } from 'express';

    export function errorHandler(
      err: Error,
      _req: Request,
      res: Response,
      _next: NextFunction
    ): void {
      console.error(err);
      res.status(500).json({
        error: 'Internal Server Error',
        message: err.message,
      });
    }
    ```

    ```typescript
    // src/services/users.ts — helper used by route
    interface User {
      id: string;
      name: string;
    }

    const users: User[] = [
      { id: '1', name: 'Alice' },
      { id: '2', name: 'Bob' },
    ];

    export async function findUser(id: string): Promise<User | undefined> {
      return users.find((u) => u.id === id);
    }
    ```

    ```typescript
    // Usage in route
    import { findUser } from './services/users.js';
    import { errorHandler } from './middleware/errorHandler.js';

    app.get('/users/:id', async (req, res, next) => {
      try {
        const user = await findUser(req.params['id']);
        if (!user) {
          res.status(404).json({ error: 'User not found' });
          return;
        }
        res.json(user);
      } catch (e) {
        next(e);
      }
    });

    app.use(errorHandler);
    ```

=== "The Explanation"

    - **`findUser(id)`** — Async helper that looks up a user by ID; returns `undefined` if not found.
    - **`next(e)`** — Passes the error to the error middleware.
    - **Error middleware must be last** — After all routes and other middleware.
    - **Four parameters** — `err` first; Express uses this to identify error handlers.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/users/1
    # {"id":"1","name":"Alice"}

    curl http://localhost:3000/users/999
    # {"error":"User not found"}
    ```

---

!!! abstract "Complete API Example"
    The following example combines routing, middleware, and error handling into a single runnable file. Run with `npx tsx src/index.ts`.

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response, NextFunction } from 'express';

    const app = express();
    const port = process.env['PORT'] ?? 3000;

    app.use(express.json());

    app.use((req, _res, next) => {
      console.log(`${req.method} ${req.path}`);
      next();
    });

    const items: { id: number; name: string }[] = [
      { id: 1, name: 'Item 1' },
      { id: 2, name: 'Item 2' },
    ];

    app.get('/items', (_req: Request, res: Response) => {
      res.json({ items });
    });

    app.get('/items/:id', (req: Request, res: Response, next: NextFunction) => {
      const id = req.params['id'];
      const item = items.find((i) => i.id === Number(id));
      if (!item) {
        res.status(404).json({ error: 'Not found' });
        return;
      }
      res.json(item);
    });

    app.post('/items', (req: Request, res: Response) => {
      const body = req.body as { name: string };
      const newItem = { id: items.length + 1, name: body.name ?? 'Unnamed' };
      items.push(newItem);
      res.status(201).json(newItem);
    });

    app.use((_req, res) => {
      res.status(404).json({ error: 'Not Found' });
    });

    app.use((err: Error, _req: Request, res: Response) => {
      console.error(err);
      res.status(500).json({ error: 'Internal Server Error' });
    });

    app.listen(port, () => {
      console.log(`Server at http://localhost:${port}`);
    });
    ```

=== "The Explanation"

    - **`items` array** — In-memory store; replace with a database in production.
    - **`next(e)`** — Not used here, but error middleware catches any thrown errors.
    - **404 before error handler** — Unmatched routes return 404; thrown errors go to the 4-arg handler.
    - **Order matters** — Routes first, then 404, then error handler last.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts
    # Server at http://localhost:3000

    curl http://localhost:3000/items
    # {"items":[{"id":1,"name":"Item 1"},{"id":2,"name":"Item 2"}]}

    curl -X POST http://localhost:3000/items -H "Content-Type: application/json" -d '{"name":"Item 3"}'
    # {"id":3,"name":"Item 3"}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| Setup | `express()`, `app.use()`, `app.listen()` |
| Routing | `app.get/post/...`, `Router`, `req.params`, `req.body` |
| Middleware | `(req, res, next) => {}`, call `next()` to continue |
| Errors | `(err, req, res, next) => {}`, use `next(err)` to forward |

!!! tip "Best Practices"
    - Use `express.json()` for JSON request bodies.
    - Mount routers with `app.use('/path', router)`.
    - Place error middleware last.
    - Use `res.status()` for non-200 responses.
