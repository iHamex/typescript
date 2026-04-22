# Security

Production TypeScript applications must defend against common attacks: injection, XSS, CSRF, and misconfiguration. This chapter covers input validation, SQL injection prevention, XSS mitigation, CSRF protection, and security headers with complete runnable examples.

## Overview

**Security** in web applications means validating input, sanitizing output, and hardening the runtime. **Input validation** rejects malformed data. **Parameterized queries** prevent SQL injection. **Output encoding** prevents XSS. **CSRF tokens** protect state-changing requests. **Security headers** harden the browser and reduce attack surface.

## What You Will Learn

- **Input validation** — Schema-based validation with Zod
- **SQL injection** — Parameterized queries and ORM safety
- **XSS** — Output encoding and Content Security Policy
- **CSRF** — Token-based protection for forms and APIs
- **Security headers** — Helmet, CORS, and best practices

## Prerequisites

You should understand Express, HTTP, and basic database concepts. Familiarity with Zod or similar validation libraries helps.

---

## Input Validation

### Concept (The "What")

**Input validation** ensures that incoming data (request body, query params, headers) conforms to expected shape and constraints. Invalid data is rejected before it reaches business logic. Use a schema library (Zod, Yup) to define rules and infer TypeScript types.

### Context (The "Why")

User input is untrusted. Malformed data can cause crashes, logic errors, or injection. Validation fails fast with clear errors. Schema-based validation gives you types and runtime checks in one place.

=== "The Code"

    ```typescript
    // src/schemas/user.ts
    import { z } from 'zod';

    export const createUserSchema = z.object({
      email: z.string().email(),
      name: z.string().min(1).max(100),
      age: z.number().int().min(0).max(150).optional(),
    });

    export type CreateUserInput = z.infer<typeof createUserSchema>;
    ```

    ```typescript
    // src/middleware/validate.ts
    import type { Request, Response, NextFunction } from 'express';
    import type { ZodSchema } from 'zod';

    export function validate<T>(schema: ZodSchema<T>) {
      return (req: Request, res: Response, next: NextFunction): void => {
        const result = schema.safeParse(req.body);
        if (!result.success) {
          res.status(400).json({
            error: 'Validation failed',
            details: result.error.flatten(),
          });
          return;
        }
        req.body = result.data;
        next();
      };
    }
    ```

    ```typescript
    // src/index.ts - Complete runnable app
    import express, { type Request, type Response } from 'express';
    import { createUserSchema } from './schemas/user.js';
    import { validate } from './middleware/validate.js';

    const app = express();
    app.use(express.json());

    app.post('/users', validate(createUserSchema), (req: Request, res: Response) => {
      const user = req.body;
      res.status(201).json({ id: 1, ...user });
    });

    const port = process.env['PORT'] ?? 3000;
    app.listen(port, () => console.log(`Server at http://localhost:${port}`));
    ```

=== "The Explanation"

    - **`z.object()`** — Defines object schema; `z.infer` gives TypeScript type.
    - **`safeParse()`** — Returns `{ success, data }` or `{ success: false, error }`.
    - **`req.body = result.data`** — Replaces body with validated, typed data.
    - **`validate(schema)`** — Factory that returns middleware for a specific schema.

=== "The Terminal Output"

    ```bash
    # Valid request
    curl -X POST http://localhost:3000/users -H "Content-Type: application/json" \
      -d '{"email":"alice@example.com","name":"Alice"}'
    # {"id":1,"email":"alice@example.com","name":"Alice"}

    # Invalid request (validation fails)
    curl -X POST http://localhost:3000/users -H "Content-Type: application/json" \
      -d '{"email":"invalid","name":""}'
    # {"error":"Validation failed","details":{...}}
    ```

---

## SQL Injection

### Concept (The "What")

**SQL injection** occurs when user input is concatenated into SQL strings. An attacker can inject malicious SQL. **Parameterized queries** (prepared statements) pass values separately; the database treats them as data, not SQL.

### Context (The "Why")

String concatenation is dangerous. Parameterized queries are the standard defense. ORMs (Prisma, TypeORM) use them by default.

!!! danger "Never Concatenate User Input into SQL"
    Always use parameterized queries or an ORM. String concatenation is a critical vulnerability.

=== "The Code"

    ```typescript
    // src/db.ts - Parameterized query example (using pg)
    import { Pool } from 'pg';

    const pool = new Pool({
      connectionString: process.env['DATABASE_URL'] ?? 'postgres://localhost:5432/demo',
      max: 10,
    });

    export async function getUserById(id: string) {
      // GOOD: Parameterized query - id is passed as data, not SQL
      const result = await pool.query('SELECT * FROM users WHERE id = $1', [id]);
      return result.rows[0] ?? null;
    }

    // BAD (never do this): const rows = await pool.query(`SELECT * FROM users WHERE id = '${id}'`);
    ```

    ```typescript
    // Prisma - parameterized by default
    // src/prisma-example.ts
    import { PrismaClient } from '@prisma/client';

    const prisma = new PrismaClient();

    export async function findUser(id: string) {
      return prisma.user.findUnique({
        where: { id },
      });
    }
    ```

=== "The Explanation"

    - **`$1` placeholders** — PostgreSQL; values passed in array; database treats as data.
    - **Never concatenate** — Use parameters always.
    - **Prisma** — Builds parameterized queries from typed input; no raw concatenation.

=== "The Terminal Output"

    ```bash
    # With valid id, returns user; with malicious id like "1' OR '1'='1",
    # parameterized query safely returns no match (no injection)
    node -e "
    const { getUserById } = await import('./dist/db.js');
    console.log(await getUserById('1'));
    "
    # { id: '1', email: 'user@example.com', ... } or null
    ```

---

## XSS (Cross-Site Scripting)

### Concept (The "What")

**XSS** occurs when untrusted data is rendered as HTML/JavaScript. **Output encoding** escapes HTML entities. **Content Security Policy (CSP)** restricts script sources.

### Context (The "Why")

If you render `user.name` in HTML without encoding, a name of `<script>stealCookies()</script>` executes. Encoding turns `<` into `&lt;` so the browser displays it, not runs it.

=== "The Code"

    ```typescript
    // src/xss.ts - Complete runnable example
    import express, { type Request, type Response } from 'express';

    function escapeHtml(str: string): string {
      const map: Record<string, string> = {
        '&': '&amp;', '<': '&lt;', '>': '&gt;',
        '"': '&quot;', "'": '&#39;',
      };
      return str.replace(/[&<>"']/g, (c) => map[c] ?? c);
    }

    const app = express();

    app.use((_req, res, next) => {
      res.setHeader('Content-Security-Policy', "default-src 'self'; script-src 'self'");
      next();
    });

    app.get('/user/:name', (req: Request, res: Response) => {
      const safeName = escapeHtml(req.params['name'] ?? '');
      res.send(`<h1>Hello, ${safeName}</h1>`);
    });

    const port = process.env['PORT'] ?? 3000;
    app.listen(port, () => console.log(`Server at http://localhost:${port}`));
    ```

=== "The Explanation"

    - **`escapeHtml`** — Prevents `<script>` from being interpreted as HTML.
    - **CSP** — Only scripts from same origin allowed; blocks inline scripts.
    - **React/Vue** — Escape by default; dangerous only with `dangerouslySetInnerHTML`.

=== "The Terminal Output"

    ```bash
    curl "http://localhost:3000/user/Alice"
    # <h1>Hello, Alice</h1>

    curl "http://localhost:3000/user/<script>alert(1)</script>"
    # <h1>Hello, &lt;script&gt;alert(1)&lt;/script&gt;</h1>
    # (rendered safely as text, not executed)
    ```

---

## CSRF (Cross-Site Request Forgery)

### Concept (The "What")

**CSRF** tricks a user's browser into making unwanted requests. **CSRF tokens** are random values stored in the session and sent with the request; the server verifies they match.

### Context (The "Why")

Without CSRF protection, an attacker can craft a page that submits a form to your app. CSRF tokens are unpredictable; the attacker can't include the correct token.

=== "The Code"

    ```typescript
    // src/csrf.ts - Complete runnable example
    import express, { type Request, type Response } from 'express';
    import cookieParser from 'cookie-parser';
    import csrf from 'csurf';

    const app = express();
    app.use(express.urlencoded({ extended: true }));
    app.use(cookieParser());
    const csrfProtection = csrf({ cookie: true });

    app.get('/form', csrfProtection, (req: Request, res: Response) => {
      res.send(`
        <form method="POST" action="/submit">
          <input type="hidden" name="_csrf" value="${req.csrfToken?.() ?? ''}">
          <input name="amount" type="number" placeholder="Amount">
          <button type="submit">Submit</button>
        </form>
      `);
    });

    app.post('/submit', csrfProtection, (req: Request, res: Response) => {
      res.json({ success: true, amount: req.body?.['amount'] });
    });

    const port = process.env['PORT'] ?? 3000;
    app.listen(port, () => console.log(`Server at http://localhost:${port}`));
    ```

=== "The Explanation"

    - **`csrf({ cookie: true })`** — Stores token in cookie.
    - **`req.csrfToken()`** — Include in form as hidden input.
    - **`csrfProtection`** — Middleware validates token on POST; rejects invalid requests.

=== "The Terminal Output"

    ```bash
    # Get form (includes CSRF token in cookie and hidden field)
    curl -c cookies.txt http://localhost:3000/form

    # Submit with valid token (extract from form, use cookie)
    curl -b cookies.txt -X POST http://localhost:3000/submit \
      -d "_csrf=TOKEN&amount=100"
    # {"success":true,"amount":"100"}
    ```

---

## Security Headers and CORS

### Concept (The "What")

**Security headers** instruct the browser how to behave. **Helmet** sets many with sensible defaults. **CORS** controls which origins can call your API.

### Context (The "Why")

Default headers can leak information. Helmet sets X-Content-Type-Options, X-Frame-Options, etc. CORS restricts which domains can make cross-origin requests.

!!! ts57 "satisfies for CORS Config"
    Use `satisfies` to ensure CORS options are correctly typed without widening to a looser type.

=== "The Code"

    ```typescript
    // src/headers.ts - Complete runnable example
    import express, { type Request, type Response } from 'express';
    import helmet from 'helmet';
    import cors, { type CorsOptions } from 'cors';

    const corsOptions = {
      origin: ['https://app.example.com', 'http://localhost:5173'],
      credentials: true,
    } satisfies CorsOptions;

    const app = express();
    app.use(helmet());
    app.use(cors(corsOptions));

    app.get('/', (_req: Request, res: Response) => {
      res.json({ message: 'Secure API' });
    });

    const port = process.env['PORT'] ?? 3000;
    app.listen(port, () => console.log(`Server at http://localhost:${port}`));
    ```

=== "The Explanation"

    - **`helmet()`** — Sets X-Content-Type-Options, X-Frame-Options, etc.
    - **`cors`** — Restrict origins; avoid `*` for credentialed requests.
    - **`satisfies cors.CorsOptions`** — TypeScript 5.7+ ensures config shape without widening.

=== "The Terminal Output"

    ```bash
    curl -I http://localhost:3000/
    # HTTP/1.1 200 OK
    # X-Content-Type-Options: nosniff
    # X-Frame-Options: SAMEORIGIN
    # ...
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| **Input validation** | Zod schema, validate before business logic |
| **SQL injection** | Parameterized queries only |
| **XSS** | Escape HTML; use CSP |
| **CSRF** | Token in form/session |
| **Headers** | Helmet; CORS with explicit origins |

!!! danger "Never Trust Input"
    All user input is untrusted. Validate and sanitize before use.
