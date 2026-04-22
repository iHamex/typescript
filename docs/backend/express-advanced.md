# Express Advanced

This chapter covers advanced Express patterns: request validation, authentication, and rate limiting. These are essential for production-ready APIs.

## Overview

Production APIs need validated input, secure authentication, and protection against abuse. We use **Zod** for validation, **JWT** with **Passport.js** for auth, and **express-rate-limit** for rate limiting—all with full TypeScript support.

## What You Will Learn

- **Request validation** — Schema-based validation with Zod
- **Authentication** — JWT strategy with Passport.js
- **Rate limiting** — Per-IP limits and custom stores
- Combining these in a complete API

## Prerequisites

You should understand [Express Basics](express-basics.md): routing, middleware, and error handling. Familiarity with JWT and HTTP headers is helpful.

---

## Request Validation with Zod

### Concept (The "What")

**Zod** is a TypeScript-first schema library. You define schemas, infer types, and validate runtime data. Invalid data produces structured errors you can return to clients.

### Context (The "Why")

`req.body` is untyped and untrusted. Validation ensures data shape and constraints before business logic runs. Zod gives you types and validation in one place.

=== "The Code"

    ```typescript
    // src/schemas/user.ts
    import { z } from 'zod';

    export const createUserSchema = z.object({
      email: z.string().email(),
      name: z.string().min(1).max(100),
      age: z.number().int().min(0).optional(),
    });

    export type CreateUserInput = z.infer<typeof createUserSchema>;
    ```

    ```typescript
    // src/middleware/validate.ts
    import { Request, Response, NextFunction } from 'express';
    import { ZodSchema } from 'zod';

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
    // Usage in route
    import { validate } from './middleware/validate.js';
    import { createUserSchema } from './schemas/user.js';

    app.post('/users', validate(createUserSchema), (req, res) => {
      const user = req.body as CreateUserInput;
      res.status(201).json({ id: 1, ...user });
    });
    ```

=== "The Explanation"

    - **`z.object()`** — Defines object schema; `z.infer` gives the TypeScript type.
    - **`safeParse()`** — Returns `{ success: true, data }` or `{ success: false, error }`.
    - **`req.body = result.data`** — Replaces body with validated, typed data.
    - **`validate(schema)`** — Factory that returns middleware for a specific schema.

=== "The Terminal Output"

    ```bash
    curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"email":"invalid"}'
    # {"error":"Validation failed","details":{...}}

    curl -X POST http://localhost:3000/users -H "Content-Type: application/json" -d '{"email":"a@b.com","name":"Alice"}'
    # {"id":1,"email":"a@b.com","name":"Alice"}
    ```

---

## Authentication with JWT and Passport.js

### Concept (The "What")

**Passport.js** is authentication middleware. Strategies (e.g. JWT) verify credentials and attach a user to `req.user`. You protect routes with a middleware that checks for a valid user.

### Context (The "Why")

APIs need to know who is making requests. JWT tokens are stateless: the server verifies the signature and extracts the payload. Passport standardizes strategy logic and integrates with Express.

| Strategy | Use Case |
|----------|----------|
| JWT | Stateless API auth |
| Local | Username/password (sessions) |
| OAuth2 | Social login |

=== "The Code"

    ```typescript
    // src/auth/jwt.strategy.ts
    import { Strategy as JwtStrategy, ExtractJwt, StrategyOptions } from 'passport-jwt';
    import passport from 'passport';

    const opts: StrategyOptions = {
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: process.env['JWT_SECRET'] ?? 'secret',
    };

    passport.use(
      new JwtStrategy(opts, (payload, done) => {
        const user = { id: payload.sub, email: payload.email };
        return done(null, user);
      })
    );

    export const jwtAuth = passport.authenticate('jwt', { session: false });
    ```

    ```typescript
    // src/index.ts
    import passport from 'passport';
    import { jwtAuth } from './auth/jwt.strategy.js';

    app.use(passport.initialize());

    app.get('/public', (_req, res) => res.json({ message: 'Public' }));

    app.get('/protected', jwtAuth, (req, res) => {
      res.json({ user: req.user });
    });
    ```

=== "The Explanation"

    - **`ExtractJwt.fromAuthHeaderAsBearerToken()`** — Reads token from `Authorization: Bearer <token>`.
    - **`passport.authenticate('jwt', { session: false })`** — JWT strategy, no session.
    - **`jwtAuth`** — Middleware; returns 401 if token is missing or invalid.
    - **`req.user`** — Set by Passport after successful authentication.

=== "The Terminal Output"

    ```bash
    curl http://localhost:3000/protected
    # {"message":"Unauthorized"}

    curl -H "Authorization: Bearer <valid-token>" http://localhost:3000/protected
    # {"user":{"id":1,"email":"user@example.com"}}
    ```

---

## Rate Limiting

### Concept (The "What")

**Rate limiting** restricts how many requests a client can make in a time window. It protects against abuse, DDoS, and brute-force attacks. `express-rate-limit` uses IP (or a custom key) and stores hits in memory or Redis.

### Context (The "Why")

Without limits, a single client can overwhelm your server. Rate limiting spreads load and blocks malicious traffic. Custom key functions let you limit per-user instead of per-IP for authenticated APIs.

=== "The Code"

    ```typescript
    // src/middleware/rateLimit.ts
    import rateLimit from 'express-rate-limit';

    export const apiLimiter = rateLimit({
      windowMs: 15 * 60 * 1000,
      max: 100,
      message: { error: 'Too many requests, try again later' },
      standardHeaders: true,
      legacyHeaders: false,
    });

    export const authLimiter = rateLimit({
      windowMs: 15 * 60 * 1000,
      max: 5,
      message: { error: 'Too many login attempts' },
    });
    ```

    ```typescript
    // Usage
    import { apiLimiter, authLimiter } from './middleware/rateLimit.js';

    app.use('/api/', apiLimiter);
    app.post('/login', authLimiter, loginHandler);
    ```

=== "The Explanation"

    - **`windowMs`** — Time window in milliseconds (15 minutes).
    - **`max`** — Max requests per window per IP.
    - **`standardHeaders`** — Sends `RateLimit-*` headers in response.
    - **`authLimiter`** — Stricter limit for login to prevent brute force.

=== "The Terminal Output"

    ```bash
    # After exceeding limit:
    curl http://localhost:3000/api/...
    # {"error":"Too many requests, try again later"}

    # Response headers include: RateLimit-Limit, RateLimit-Remaining
    ```

---

!!! danger "Production Security"
    Use a strong `JWT_SECRET` from environment variables. Never commit secrets. Apply stricter rate limits to auth endpoints.

## Complete Runnable Example

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response } from 'express';
    import { z } from 'zod';
    import rateLimit from 'express-rate-limit';
    import jwt from 'jsonwebtoken';
    import { validate } from './middleware/validate.js';

    const app = express();
    const JWT_SECRET = process.env['JWT_SECRET'] ?? 'dev-secret';

    app.use(express.json());

    const limiter = rateLimit({
      windowMs: 60 * 1000,
      max: 10,
      message: { error: 'Too many requests' },
    });
    app.use(limiter);

    const loginSchema = z.object({
      email: z.string().email(),
      password: z.string().min(6),
    });

    app.post('/login', validate(loginSchema), (req: Request, res: Response) => {
      const { email } = req.body as z.infer<typeof loginSchema>;
      const token = jwt.sign(
        { sub: 1, email },
        JWT_SECRET,
        { expiresIn: '1h' }
      );
      res.json({ token });
    });

    function authMiddleware(req: Request, res: Response, next: () => void) {
      const auth = req.headers['authorization'];
      const token = auth?.startsWith('Bearer ') ? auth.slice(7) : null;
      if (!token) {
        res.status(401).json({ error: 'Unauthorized' });
        return;
      }
      try {
        const payload = jwt.verify(token, JWT_SECRET) as { sub: number; email: string };
        (req as Request & { user: unknown }).user = payload;
        next();
      } catch {
        res.status(401).json({ error: 'Invalid token' });
      }
    }

    app.get('/me', authMiddleware, (req: Request, res: Response) => {
      const user = (req as Request & { user: unknown }).user;
      res.json({ user });
    });

    app.listen(3000, () => console.log('Server at http://localhost:3000'));
    ```

=== "The Explanation"

    - **`validate(loginSchema)`** — Zod middleware validates body before handler.
    - **`jwt.sign`** — Creates token with `sub` (user ID) and `email`.
    - **`authMiddleware`** — Extracts Bearer token, verifies with `jwt.verify`, attaches payload to `req.user`.
    - **`limiter`** — Applied globally; 10 requests per minute per IP.

=== "The Terminal Output"

    ```bash
    npx tsx src/index.ts

    curl -X POST http://localhost:3000/login -H "Content-Type: application/json" -d '{"email":"a@b.com","password":"secret123"}'
    # {"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}

    curl -H "Authorization: Bearer <token>" http://localhost:3000/me
    # {"user":{"sub":1,"email":"a@b.com"}}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| Validation | Zod schema + `safeParse` + middleware |
| Auth | Passport JWT strategy or custom middleware |
| Rate limit | `express-rate-limit` with `windowMs` and `max` |

!!! tip "Best Practices"
    - Validate all user input before processing.
    - Use strong `JWT_SECRET` and short expiry in production.
    - Apply stricter rate limits to auth endpoints.
    - Return consistent error shapes (e.g. `{ error, details }`).
