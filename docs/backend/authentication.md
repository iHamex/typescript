# Authentication

Authentication verifies who a user is. Backend APIs need secure, scalable auth. This chapter covers **JWT**, **sessions**, **OAuth2**, and **Passport.js** with TypeScript—the main patterns for protecting APIs.

## Overview

**Authentication** answers "who are you?" **Authorization** answers "what can you do?" We focus on authentication: verifying identity via credentials (password), tokens (JWT), or third-party providers (OAuth2). Passport.js standardizes strategies and integrates with Express.

## What You Will Learn

- **JWT** — Stateless tokens, signing, verification
- **Sessions** — Server-side session storage
- **OAuth2** — Social login (Google, GitHub)
- **Passport.js** — Strategies and middleware
- Complete runnable examples for each pattern

## Prerequisites

You should understand Express middleware and HTTP (cookies, headers). Basic cryptography (hashing, signing) helps. Familiarity with [Express Advanced](express-advanced.md) (validation, auth) is useful.

---

## JWT (JSON Web Tokens)

### Concept (The "What")

A **JWT** is a signed token with three parts: header, payload, signature. The payload contains claims (e.g. `sub` for user ID, `exp` for expiry). The server signs with a secret; verification ensures the token wasn't tampered with.

### Context (The "Why")

JWTs are stateless: the server doesn't store sessions. They work across services and scale horizontally. Use short expiry and refresh tokens for security.

| Part | Purpose |
|------|---------|
| Header | Algorithm (e.g. HS256) |
| Payload | Claims (sub, exp, iat) |
| Signature | HMAC of header+payload with secret |

=== "The Code"

    ```typescript
    // src/auth/jwt.ts
    import jwt from 'jsonwebtoken';

    const SECRET = process.env['JWT_SECRET'] ?? 'dev-secret';

    export interface JwtPayload {
      sub: number;
      email: string;
      iat?: number;
      exp?: number;
    }

    export function signToken(payload: Omit<JwtPayload, 'iat' | 'exp'>): string {
      return jwt.sign(payload, SECRET, { expiresIn: '1h' });
    }

    export function verifyToken(token: string): JwtPayload {
      return jwt.verify(token, SECRET) as JwtPayload;
    }
    ```

    ```typescript
    // Login route
    app.post('/login', (req, res) => {
      const { email, password } = req.body;
      // Validate credentials (e.g. bcrypt compare)
      const user = { id: 1, email };
      const token = signToken({ sub: user.id, email: user.email });
      res.json({ token });
    });

    // Protected route
    function authMiddleware(req: Request, res: Response, next: NextFunction) {
      const auth = req.headers['authorization'];
      const token = auth?.startsWith('Bearer ') ? auth.slice(7) : null;
      if (!token) {
        res.status(401).json({ error: 'Unauthorized' });
        return;
      }
      try {
        (req as Request & { user: JwtPayload }).user = verifyToken(token);
        next();
      } catch {
        res.status(401).json({ error: 'Invalid token' });
      }
    }
    ```

=== "The Explanation"

    - **`jwt.sign`** — Creates token; `expiresIn` sets `exp` claim.
    - **`jwt.verify`** — Verifies signature and expiry; throws if invalid.
    - **`Authorization: Bearer <token>`** — Standard header for API auth.
    - **`sub`** — Subject; typically user ID.

=== "The Terminal Output"

    ```bash
    curl -X POST http://localhost:3000/login -H "Content-Type: application/json" -d '{"email":"a@b.com","password":"secret"}'
    # {"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."}

    curl -H "Authorization: Bearer <token>" http://localhost:3000/me
    # {"user":{"sub":1,"email":"a@b.com"}}
    ```

---

## Sessions

### Concept (The "What")

**Sessions** store user state on the server. The client gets a session ID (in a cookie); the server looks up the session on each request. Session data (e.g. user ID) is server-side only.

### Context (The "Why")

Sessions are good for traditional web apps with cookies. The server controls invalidation. Use secure, httpOnly cookies. Store sessions in Redis for scalability.

| Store | Use Case |
|-------|----------|
| Memory | Dev only |
| Redis | Production, horizontal scaling |
| Database | Simpler, single server |

=== "The Code"

    ```typescript
    // src/index.ts
    import express from 'express';
    import session from 'express-session';

    const app = express();
    app.use(express.json());

    app.use(
      session({
        secret: process.env['SESSION_SECRET'] ?? 'dev-secret',
        resave: false,
        saveUninitialized: false,
        cookie: {
          secure: process.env['NODE_ENV'] === 'production',
          httpOnly: true,
          maxAge: 24 * 60 * 60 * 1000,
        },
      })
    );

    app.post('/login', (req, res) => {
      const { email, password } = req.body;
      // Validate credentials
      (req.session as Express.Session & { userId: number }).userId = 1;
      res.json({ ok: true });
    });

    app.get('/me', (req, res) => {
      const userId = (req.session as Express.Session & { userId?: number }).userId;
      if (!userId) {
        res.status(401).json({ error: 'Unauthorized' });
        return;
      }
      res.json({ userId });
    });

    app.post('/logout', (req, res) => {
      req.session.destroy(() => res.json({ ok: true }));
    });
    ```

=== "The Explanation"

    - **`express-session`** — Middleware; creates `req.session`.
    - **`secret`** — Signs session ID cookie.
    - **`httpOnly`** — Prevents XSS from reading cookie.
    - **`secure`** — HTTPS only in production.
    - **`req.session.destroy`** — Invalidates session.

=== "The Terminal Output"

    ```bash
    curl -X POST http://localhost:3000/login -H "Content-Type: application/json" -d '{"email":"a@b.com","password":"secret"}' -c cookies.txt
    # {"ok":true}

    curl http://localhost:3000/me -b cookies.txt
    # {"userId":1}
    ```

---

## OAuth2 and Passport.js

### Concept (The "What")

**OAuth2** lets users sign in with external providers (Google, GitHub). The client redirects to the provider; the provider redirects back with an authorization code. The server exchanges the code for tokens and fetches user info. **Passport.js** encapsulates this in strategies.

### Context (The "Why")

Users prefer "Sign in with Google" over creating accounts. OAuth2 delegates credential handling to trusted providers. Passport strategies handle the flow.

| Strategy | Provider |
|----------|----------|
| google | Google OAuth2 |
| github | GitHub OAuth2 |
| facebook | Facebook |

=== "The Code"

    ```typescript
    // src/auth/passport.ts
    import passport from 'passport';
    import { Strategy as GoogleStrategy } from 'passport-google-oauth20';

    passport.use(
      new GoogleStrategy(
        {
          clientID: process.env['GOOGLE_CLIENT_ID']!,
          clientSecret: process.env['GOOGLE_CLIENT_SECRET']!,
          callbackURL: '/auth/google/callback',
        },
        (_accessToken, _refreshToken, profile, done) => {
          const user = {
            id: profile.id,
            email: profile.emails?.[0]?.value,
            name: profile.displayName,
          };
          done(null, user);
        }
      )
    );

    passport.serializeUser((user, done) => done(null, user));
    passport.deserializeUser((user, done) => done(null, user));
    ```

    ```typescript
    // Routes
    app.use(passport.initialize());
    app.use(passport.session());

    app.get('/auth/google', passport.authenticate('google', { scope: ['profile', 'email'] }));
    app.get(
      '/auth/google/callback',
      passport.authenticate('google', { failureRedirect: '/login' }),
      (req, res) => res.redirect('/dashboard')
    );
    ```

=== "The Explanation"

    - **`GoogleStrategy`** — Handles OAuth2 flow with Google.
    - **`callbackURL`** — Where Google redirects after auth.
    - **`serializeUser`** — Store user in session.
    - **`deserializeUser`** — Restore user from session.
    - **`passport.authenticate('google')** — Initiates or completes flow.

---

## Password Hashing

### Concept (The "What")

Passwords must never be stored in plain text. **bcrypt** hashes passwords with a salt. Verification hashes the input and compares. Use a high cost factor (e.g. 12) for security.

### Context (The "Why")

Plain-text passwords are catastrophic if the DB is leaked. bcrypt is slow by design, resisting brute force. Salt prevents rainbow-table attacks.

=== "The Code"

    ```typescript
    import bcrypt from 'bcrypt';

    const SALT_ROUNDS = 12;

    export async function hashPassword(password: string): Promise<string> {
      return bcrypt.hash(password, SALT_ROUNDS);
    }

    export async function verifyPassword(password: string, hash: string): Promise<boolean> {
      return bcrypt.compare(password, hash);
    }

    // Registration
    const hashed = await hashPassword(req.body.password);
    await userRepo.save({ email, password: hashed });

    // Login
    const valid = await verifyPassword(password, user.password);
    if (!valid) throw new UnauthorizedException('Invalid credentials');
    ```

=== "The Explanation"

    - **`bcrypt.hash`** — Generates salt and hash.
    - **`bcrypt.compare`** — Constant-time comparison.
    - **SALT_ROUNDS** — Higher = slower, more secure; 12 is a good default.

=== "The Terminal Output"

    ```bash
    # Registration: hash stored in DB
    # Login: bcrypt.compare returns true for correct password
    # Invalid password: throw UnauthorizedException
    ```

---

!!! danger "Never Store Plain-Text Passwords"
    Always hash passwords with bcrypt or argon2. The example uses base64 for brevity—use bcrypt in production.

## Complete Runnable Example (JWT)

=== "The Code"

    ```typescript
    // src/index.ts
    import express, { Request, Response, NextFunction } from 'express';
    import jwt from 'jsonwebtoken';

    const app = express();
    const SECRET = 'dev-secret';

    app.use(express.json());

    const users: { id: number; email: string; passwordHash: string }[] = [];

    function authMiddleware(req: Request, res: Response, next: NextFunction) {
      const auth = req.headers['authorization'];
      const token = auth?.startsWith('Bearer ') ? auth.slice(7) : null;
      if (!token) {
        res.status(401).json({ error: 'Unauthorized' });
        return;
      }
      try {
        const payload = jwt.verify(token, SECRET) as { sub: number; email: string };
        (req as Request & { user: typeof payload }).user = payload;
        next();
      } catch {
        res.status(401).json({ error: 'Invalid token' });
      }
    }

    app.post('/register', (req, res) => {
      const { email, password } = req.body;
      const user = {
        id: users.length + 1,
        email,
        passwordHash: Buffer.from(password).toString('base64'), // Use bcrypt in production
      };
      users.push(user);
      const token = jwt.sign({ sub: user.id, email }, SECRET, { expiresIn: '1h' });
      res.status(201).json({ token, user: { id: user.id, email } });
    });

    app.post('/login', (req, res) => {
      const { email, password } = req.body;
      const user = users.find((u) => u.email === email);
      if (!user || user.passwordHash !== Buffer.from(password).toString('base64')) {
        res.status(401).json({ error: 'Invalid credentials' });
        return;
      }
      const token = jwt.sign({ sub: user.id, email }, SECRET, { expiresIn: '1h' });
      res.json({ token });
    });

    app.get('/me', authMiddleware, (req, res) => {
      res.json({ user: (req as Request & { user: unknown }).user });
    });

    app.listen(3000, () => console.log('Auth API at http://localhost:3000'));
    ```

=== "The Explanation"

    - **`authMiddleware`** — Extracts Bearer token from `Authorization` header, verifies with `jwt.verify`, attaches payload to `req.user`.
    - **`/register`** — Creates user; in production use bcrypt for `passwordHash`.
    - **`/login`** — Finds user by email, compares password hash, returns JWT.
    - **`/me`** — Protected route; requires valid token in header.

=== "The Terminal Output"

    ```bash
    curl -X POST http://localhost:3000/register -H "Content-Type: application/json" -d '{"email":"a@b.com","password":"secret"}'
    # {"token":"eyJ...","user":{"id":1,"email":"a@b.com"}}

    curl -H "Authorization: Bearer <token>" http://localhost:3000/me
    # {"user":{"sub":1,"email":"a@b.com"}}
    ```

---

## Summary

| Topic | Key Takeaway |
|-------|--------------|
| JWT | Stateless; sign/verify with secret; short expiry |
| Sessions | Server-side state; cookie with session ID |
| OAuth2 | Delegated auth; Passport strategies |
| Passwords | bcrypt hash; never store plain text |

!!! tip "Best Practices"
    - Use HTTPS in production.
    - JWT: short expiry (15–60 min), refresh tokens for long sessions.
    - Sessions: httpOnly, secure cookies; Redis store for scale.
    - Always hash passwords with bcrypt or argon2.
