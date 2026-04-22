# REST APIs

REST (Representational State Transfer) is an architectural style for APIs. Resources are identified by URLs, and HTTP methods define actions. This chapter covers RESTful design, versioning, pagination, and filtering with TypeScript.

## Overview

A **REST API** exposes resources as URLs. `GET /users` lists users; `GET /users/1` fetches one; `POST /users` creates; `PUT`/`PATCH` update; `DELETE` removes. Status codes and headers convey results. Versioning, pagination, and filtering make APIs scalable and client-friendly.

## What You Will Learn

- **RESTful design** — Resources, methods, status codes
- **Versioning** — URL vs header-based
- **Pagination** — Offset and cursor-based
- **Filtering and sorting** — Query parameters
- A complete type-safe REST API example

## Prerequisites

You should understand Express or NestJS basics and HTTP (methods, status codes, headers). Familiarity with JSON and async/await is required.

---

## RESTful Design

### Concept (The "What")

REST uses **resources** (nouns) and **HTTP methods** (verbs). URLs identify resources; methods define actions. Responses use appropriate status codes and `Content-Type`.

### Context (The "Why")

Consistent design makes APIs predictable. Clients know `GET /users/1` fetches a user. Status codes (200, 201, 404, 500) convey outcome without parsing bodies.

| Method | Action | Example |
|--------|--------|---------|
| GET | Read | `GET /users`, `GET /users/1` |
| POST | Create | `POST /users` |
| PUT | Replace | `PUT /users/1` |
| PATCH | Partial update | `PATCH /users/1` |
| DELETE | Remove | `DELETE /users/1` |

| Status | Meaning |
|--------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content (success, no body) |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Not Found |
| 500 | Internal Server Error |

=== "The Code"

    ```typescript
    // Express example
    app.get('/users', (req, res) => {
      res.json({ data: users });
    });

    app.get('/users/:id', (req, res) => {
      const user = users.find((u) => u.id === Number(req.params.id));
      if (!user) return res.status(404).json({ error: 'Not found' });
      res.json(user);
    });

    app.post('/users', (req, res) => {
      const user = { id: nextId++, ...req.body };
      users.push(user);
      res.status(201).json(user);
    });

    app.delete('/users/:id', (req, res) => {
      const idx = users.findIndex((u) => u.id === Number(req.params.id));
      if (idx === -1) return res.status(404).json({ error: 'Not found' });
      users.splice(idx, 1);
      res.status(204).send();
    });
    ```

=== "The Explanation"

    - **201** — Created; include `Location` header with new resource URL when appropriate.
    - **204** — Success with no body (common for DELETE).
    - **404** — Resource not found; consistent error shape.

---

## Versioning

### Concept (The "What")

**API versioning** lets you introduce breaking changes without breaking existing clients. Common approaches: URL path (`/v1/users`), query param (`/users?version=1`), or header (`Accept: application/vnd.api+json;version=1`).

### Context (The "Why")

Clients depend on response shape and behavior. Changing fields or semantics breaks them. Versioning isolates changes and allows gradual migration.

| Strategy | Pros | Cons |
|----------|------|------|
| URL path | Simple, cacheable | Duplicates routes |
| Query param | Single base URL | Less visible |
| Header | Clean URLs | Requires client support |

=== "The Code"

    ```typescript
    // URL path versioning
    const v1Router = express.Router();
    v1Router.get('/users', (req, res) => res.json({ version: 1, users: [] }));

    const v2Router = express.Router();
    v2Router.get('/users', (req, res) => res.json({ version: 2, data: { users: [] } }));

    app.use('/v1', v1Router);
    app.use('/v2', v2Router);
    ```

=== "The Explanation"

    - **`/v1/users`** — Version 1 response shape.
    - **`/v2/users`** — Version 2 with different envelope (`data`).
    - **Deprecation** — Use `Deprecation` or `Sunset` headers for old versions.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/v1/users
    # {"version":1,"users":[]}

    curl http://localhost:3000/v2/users
    # {"version":2,"data":{"users":[]}}
    ```

---

## Pagination

### Concept (The "What")

**Pagination** limits response size. **Offset-based** uses `page` and `limit`; **cursor-based** uses a cursor (e.g. last ID or encoded token) for the next page. Cursor-based scales better for large datasets.

### Context (The "Why")

Returning thousands of records is slow and wasteful. Pagination reduces payload and improves performance. Cursor-based avoids offset drift when data changes during pagination.

| Type | Params | Use Case |
|------|--------|----------|
| Offset | `page`, `limit` | Simple, small datasets |
| Cursor | `cursor`, `limit` | Large datasets, real-time |

=== "The Code"

    ```typescript
    // Offset pagination
    interface PaginationParams {
      page?: number;
      limit?: number;
    }

    function paginate<T>(items: T[], { page = 1, limit = 10 }: PaginationParams) {
      const offset = (page - 1) * limit;
      const data = items.slice(offset, offset + limit);
      return {
        data,
        meta: {
          page,
          limit,
          total: items.length,
          totalPages: Math.ceil(items.length / limit),
        },
      };
    }

    // users from RESTful Design or database
    const users = [{ id: 1, name: 'Alice' }, { id: 2, name: 'Bob' }, { id: 3, name: 'Carol' }];

    app.get('/users', (req, res) => {
      const page = Number(req.query.page) || 1;
      const limit = Math.min(Number(req.query.limit) || 10, 100);
      const params = { page, limit } satisfies PaginationParams;
      res.json(paginate(users, params));
    });
    ```

=== "The Explanation"

    - **`page`, `limit`** — Query params; default `page=1`, `limit=10`.
    - **`meta`** — Client can build "next" link and total pages.
    - **Cap `limit`** — Prevent excessive responses (e.g. max 100).

=== "The Terminal Output"

    ```bash
    curl "http://localhost:3000/users?page=1&limit=2"
    # {"data":[{"id":1,"name":"Alice"},{"id":2,"name":"Bob"}],"meta":{"page":1,"limit":2,"total":3,"totalPages":2}}
    ```

---

## Filtering and Sorting

### Concept (The "What")

**Filtering** narrows results by criteria (e.g. `?status=active`). **Sorting** orders results (e.g. `?sort=-createdAt`). Query params are the standard mechanism.

### Context (The "Why")

Clients need to search and order data. Filtering and sorting in the API avoid over-fetching and client-side processing. Consistent param names simplify client code.

=== "The Code"

    ```typescript
    interface FilterSortParams {
      status?: string;
      sort?: string;
      order?: 'asc' | 'desc';
    }

    function filterAndSort<T extends { status?: string; createdAt: Date }>(
      items: T[],
      { status, sort = 'createdAt', order = 'desc' }: FilterSortParams
    ): T[] {
      let result = items;
      if (status) result = result.filter((i) => i.status === status);
      result = [...result].sort((a, b) => {
        const aVal = (a as Record<string, unknown>)[sort];
        const bVal = (b as Record<string, unknown>)[sort];
        const cmp = aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
        return order === 'asc' ? cmp : -cmp;
      });
      return result;
    }

    const users = [
      { id: 1, name: 'Alice', status: 'active' as const, createdAt: new Date('2024-01-01') },
      { id: 2, name: 'Bob', status: 'inactive' as const, createdAt: new Date('2024-01-02') },
      { id: 3, name: 'Carol', status: 'active' as const, createdAt: new Date('2024-01-03') },
    ];

    app.get('/users', (req, res) => {
      const filtered = filterAndSort(users, {
        status: req.query.status as string,
        sort: (req.query.sort as string) || 'createdAt',
        order: (req.query.order as 'asc' | 'desc') || 'desc',
      });
      res.json(paginate(filtered, { page: 1, limit: 10 }));
    });
    ```

=== "The Explanation"

    - **`?status=active`** — Filter by status.
    - **`?sort=name&order=asc`** — Sort by name ascending.
    - **`-createdAt`** — Alternative convention: minus prefix = desc.

=== "The Terminal Output"

    ```bash
    curl "http://localhost:3000/users?status=active&sort=name&order=asc"
    # [{"id":1,"name":"Alice","status":"active",...}]
    ```

---

!!! note "REST Best Practices"
    Use plural nouns for resources (`/users`), consistent status codes, and version your API from the start.

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response } from 'express';

    const app = express();
    app.use(express.json());

    interface User {
      id: number;
      name: string;
      email: string;
      status: 'active' | 'inactive';
      createdAt: Date;
    }

    const users: User[] = [
      { id: 1, name: 'Alice', email: 'a@b.com', status: 'active', createdAt: new Date() },
      { id: 2, name: 'Bob', email: 'b@b.com', status: 'inactive', createdAt: new Date() },
    ];

    app.get('/v1/users', (req: Request, res: Response) => {
      const page = Math.max(1, Number(req.query.page) || 1);
      const limit = Math.min(100, Math.max(1, Number(req.query.limit) || 10));
      const status = req.query.status as string | undefined;
      let filtered = users;
      if (status) filtered = filtered.filter((u) => u.status === status);
      const offset = (page - 1) * limit;
      const data = filtered.slice(offset, offset + limit);
      res.json({
        data,
        meta: { page, limit, total: filtered.length },
      });
    });

    app.get('/v1/users/:id', (req: Request, res: Response) => {
      const user = users.find((u) => u.id === Number(req.params.id));
      if (!user) return res.status(404).json({ error: 'Not found' });
      res.json(user);
    });

    app.post('/v1/users', (req: Request, res: Response) => {
      const user: User = {
        id: users.length + 1,
        name: req.body.name,
        email: req.body.email,
        status: req.body.status ?? 'active',
        createdAt: new Date(),
      };
      users.push(user);
      res.status(201).json(user);
    });

    app.listen(3000, () => console.log('API at http://localhost:3000'));
    ```

=== "The Explanation"

    - **`User` interface** — Type-safe shape for in-memory users.
    - **`req.query.page`** — Pagination; `Math.max`/`Math.min` enforce bounds.
    - **`req.body`** — POST body; add validation (e.g. Zod) in production.
    - **Versioned path** — `/v1/users` allows future `/v2/users` without breaking clients.

=== "The Terminal Output"

    ```bash
    curl "http://localhost:3000/v1/users?page=1&limit=2&status=active"
    # {"data":[...],"meta":{"page":1,"limit":2,"total":1}}

    curl -X POST http://localhost:3000/v1/users -H "Content-Type: application/json" -d '{"name":"Carol","email":"c@b.com"}'
    # {"id":3,"name":"Carol",...}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| REST | Resources + HTTP methods + status codes |
| Versioning | URL path (`/v1/`) or header |
| Pagination | Offset (`page`, `limit`) or cursor |
| Filtering | Query params; consistent naming |

!!! tip "Best Practices"
    - Use plural nouns for resources (`/users`, not `/user`).
    - Return consistent error shape `{ error, details? }`.
    - Document with OpenAPI/Swagger.
    - Support `Accept` and `Content-Type` headers.
